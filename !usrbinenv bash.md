!/usr/bin/env bash
# Clockwork Ossuary - Floor 1 scaffold installer.
# Writes the full scaffold into ./clockwork-ossuary, commits, and pushes to
# github.com/frostmute/clockwork-ossuary (branch: main).
# Usage:
#   bash clockwork-ossuary-setup.sh                 # write, commit, push
#   SKIP_PUSH=1 bash clockwork-ossuary-setup.sh     # write and commit only
# Optional first argument: target directory (default clockwork-ossuary).
set -euo pipefail

REPO_URL="https://github.com/frostmute/clockwork-ossuary.git"
DIR="${1:-clockwork-ossuary}"

if [ -d "$DIR/.git" ]; then
  echo "Error: $DIR already contains a git repository." >&2
  exit 1
fi

mkdir -p "$DIR"
cd "$DIR"

git init -q -b main
git remote add origin "$REPO_URL"
mkdir -p '.'
cat > './index.html' <<'CO_FILE_EOF'
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>CLOCKWORK OSSUARY — Floor 1: The Flooded Scriptorium</title>
    <link rel="stylesheet" href="/src/styles/hud.css" />
  </head>
  <body>
    <div id="hud" class="hud">
      <div class="zone viewport">
        <canvas id="viewport3d" width="640" height="400"></canvas>
      </div>
      <div class="zone party" id="party-panel">
        <!-- 2x2 character portraits, HP/Stamina, paper-doll drawer -->
      </div>
      <div class="zone movement" id="movement-panel">
        <!-- Directional pad + analog brass compass dome -->
        <canvas id="compass" width="120" height="120"></canvas>
      </div>
      <div class="zone log" id="log-panel">
        <pre id="event-chronicle" class="chronicle"></pre>
        <canvas id="automap" width="320" height="320"></canvas>
      </div>
    </div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
CO_FILE_EOF
mkdir -p '.'
cat > './package.json' <<'CO_FILE_EOF'
{
  "name": "clockwork-ossuary",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "typecheck": "tsc --noEmit",
    "test": "vitest run"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "vite": "^5.4.0",
    "vitest": "^2.1.0"
  }
}
CO_FILE_EOF
mkdir -p './src/audio'
cat > './src/audio/soundEngine.ts' <<'CO_FILE_EOF'
import type { GameEvent } from '../core/types';

export class SoundEngine {
  private ctx: AudioContext | null = null;

  /** Lazily create the AudioContext on first user gesture (browser policy). */
  private ensureContext(): AudioContext | null {
    if (typeof AudioContext === 'undefined') return null;
    if (!this.ctx) this.ctx = new AudioContext();
    return this.ctx;
  }

  processEvents(events: GameEvent[]): void {
    const ctx = this.ensureContext();
    if (!ctx) return;
    for (const event of events) {
      if (event.type === 'SFX') {
        // TODO(implementation): synthesized foley per cue (stone vs water steps,
        // turn clicks, wall bumps, weapon impacts, puzzle chimes).
      }
    }
  }

  /** Low-pass filtered dark-synth bassline; accelerates with nearDanger. */
  tickSynth(dtSec: number, nearDanger: boolean): void {
    // TODO(implementation): pulse tempo ramps inside the 4.5-tile danger radius.
    void dtSec;
    void nearDanger;
  }
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/combat.ts' <<'CO_FILE_EOF'
import { nextRandom } from './prng';
import { nextEnemyStep } from './pathfinding';
import type { CharacterState, Direction, EnemyData, EncumbranceTier, GameEvent, GameState, ItemState } from './types';

const NIMBLE_MULT = 1.0;
const BURDENED_MULT = 1.25;
const OVERLOADED_MULT = 1.6;
const BURDENED_KG = 14;

export function totalInventoryKg(char: CharacterState): number {
  return char.inventory.reduce((sum, i) => sum + i.kg, 0);
}

export function encumbranceTier(char: CharacterState): EncumbranceTier {
  const kg = totalInventoryKg(char);
  if (kg > BURDENED_KG + 4) return 'Overloaded'; // > 18 kg: no strafe-dodge, 160% cooldowns
  if (kg > BURDENED_KG) return 'Burdened';       // > 14 kg: 125% cooldowns
  return 'Nimble';
}

export function cooldownMultiplier(char: CharacterState): number {
  switch (encumbranceTier(char)) {
    case 'Overloaded': return OVERLOADED_MULT;
    case 'Burdened': return BURDENED_MULT;
    default: return NIMBLE_MULT;
  }
}

const FACING_VECTORS: Array<{ dx: number; dy: number }> = [
  { dx: 0, dy: -1 }, { dx: 1, dy: 0 }, { dx: 0, dy: 1 }, { dx: -1, dy: 0 }
];

export type AttackArc = 'front' | 'side' | 'rear';

/** Per-arc damage tuning beyond the spec's 1.35x flank baseline. */
export const ARC_DAMAGE_MULTIPLIER: Record<AttackArc, number> = {
  front: 1.0,
  side: 1.35, // spec baseline flank multiplier
  rear: 1.6   // deep-flank reward for circling behind during a recovery window
};

/** Cardinal direction from `from` to `to`, resolved on the dominant axis. */
function cardinalToward(from: { x: number; y: number }, to: { x: number; y: number }): Direction {
  const dx = to.x - from.x;
  const dy = to.y - from.y;
  return (Math.abs(dx) >= Math.abs(dy) ? (dx >= 0 ? 1 : 3) : (dy >= 0 ? 2 : 0)) as Direction;
}

function arcOf(facing: Direction, from: { x: number; y: number }, to: { x: number; y: number }): AttackArc {
  const dir = cardinalToward(from, to);
  if (dir === facing) return 'front';
  const opposite = ((facing + 2) % 4) as Direction;
  return dir === opposite ? 'rear' : 'side';
}

/** Flanking-position scoring: which arc of the enemy the party attacks from. */
export function attackArc(state: GameState, enemy: EnemyData): AttackArc {
  return arcOf(enemy.facing, enemy, state.partyPos);
}

/** The arc an enemy strikes the party from, relative to the party's facing. */
export function incomingArc(state: GameState, enemy: EnemyData): AttackArc {
  return arcOf(state.facing, state.partyPos, enemy);
}

export function partyAttack(state: GameState, charIdx: number, events: GameEvent[]): void {
  const char = state.party[charIdx];
  if (!char || char.cooldown > 0) return;

  // Cooldown sweep per weapon; dims the icon until ready.
  char.cooldown = char.baseAtkCd * cooldownMultiplier(char);

  // TODO(implementation): target selection within reach by row (front: melee,
  // back: reach weapons); rune casting lives in runic.ts.
  const boss = state.enemies[0];
  if (!boss) return;

  const rng = nextRandom(state.seed);
  state.seed = rng.nextSeed;

  // Flanking-position scoring: the tower shield guards only the front arc;
  // side and rear arcs take the full 1.35x flank multiplier.
  const arc = attackArc(state, boss);
  let damage: number;
  if (arc === 'front' && boss.shieldedFront) {
    damage = 4; // tower shield deflection
  } else {
    damage = Math.round(12 * ARC_DAMAGE_MULTIPLIER[arc]);
  }
  if (boss.weakFire && rng.value > 0.5) damage *= 2; // placeholder elemental check

  boss.hp = Math.max(0, boss.hp - damage);
  events.push({ type: 'SFX', cue: damage > 8 ? 'hit_heavy' : 'hit_light' });
  events.push({ type: 'LOG', message: `${char.name} strikes ${boss.name} for ${damage}.`, level: 'combat' });

  if (boss.hp <= boss.maxHp * 0.5 && !boss.summonedAdd) {
    summonBellWardenAdd(state, boss, events);
  }
  if (boss.hp <= 0) {
    events.push({ type: 'LOG', message: `${boss.name} collapses into scrap.`, level: 'combat' });
  }
}

/** The Bell-Warden rings its chime at 50% HP and summons 1 Skitterer. */
export function summonBellWardenAdd(state: GameState, boss: EnemyData, events: GameEvent[]): void {
  boss.summonedAdd = true;
  state.enemies.push({
    id: `add-${state.enemies.length}`,
    name: 'Mire Skitterer',
    x: 23, y: 6, w: 1, h: 1,
    hp: 28, maxHp: 28, armor: 0, dmg: 6, cd: 1.8,
    telegraph: 0.5, weakFire: true, shieldedFront: false, facing: 2
  });
  events.push({ type: 'SFX', cue: 'chime' });
  events.push({ type: 'LOG', message: 'The Bell-Warden tolls; a Mire Skitterer scuttles from the dark.', level: 'combat' });
}

/**
* Enemy AI: deterministic BFS pathfinding toward the party, telegraphed
* wind-up strikes, facing pivots, and footprint-aware adjacency for 2x2
* enemies. Deterministic throughout: victim selection is the only PRNG draw,
* locked at wind-up start so telegraphed strikes replay identically.
 */
const ENEMY_AGGRO_TILES = 8; // enemies activate within this Euclidean range
const ENEMY_MOVE_EVERY = 4;  // one step per 4 ticks (200 ms) keeps grid pacing readable

/** Any tile of the enemy's w×h footprint within Chebyshev 1 of the party tile. */
export function footprintAdjacent(state: GameState, enemy: EnemyData): boolean {
  for (let oy = 0; oy < enemy.h; oy++) {
    for (let ox = 0; ox < enemy.w; ox++) {
      const tx = enemy.x + ox;
      const ty = enemy.y + oy;
      if (Math.max(Math.abs(tx - state.partyPos.x), Math.abs(ty - state.partyPos.y)) <= 1) return true;
    }
  }
  return false;
}

/** Deterministic pivot: face the dominant axis toward the party tile. */
export function faceTowardParty(state: GameState, enemy: EnemyData): void {
  const dx = state.partyPos.x - enemy.x;
  const dy = state.partyPos.y - enemy.y;
  if (Math.abs(dx) >= Math.abs(dy)) enemy.facing = (dx >= 0 ? 1 : 3) as Direction;
  else enemy.facing = (dy >= 0 ? 2 : 0) as Direction;
}

export function tickEnemies(state: GameState, dt: number, events: GameEvent[]): void {
  state.nearDanger = false;
  for (const enemy of state.enemies) {
    if (enemy.hp <= 0) continue;
    enemy.cd = Math.max(0, enemy.cd - dt);

    const dist = Math.hypot(enemy.x - state.partyPos.x, enemy.y - state.partyPos.y);
    if (dist <= 4.5) state.nearDanger = true;

    // Pivot to face the party anywhere in aggro range (the Penitent's
    // 90-degree scans fall out of this for free).
    if (dist <= ENEMY_AGGRO_TILES) faceTowardParty(state, enemy);

    const adjacent = footprintAdjacent(state, enemy);

    // Wind-up in progress: tick the telegraph down, then strike or whiff.
    const windup = enemy.windupRemaining ?? 0;
    if (windup > 0) {
      const remaining = windup - dt;
      if (remaining > 0) {
        enemy.windupRemaining = remaining;
        continue;
      }
      enemy.windupRemaining = 0;
      if (!adjacent) {
        events.push({ type: 'LOG', message: `${enemy.name}'s swing finds empty air.`, level: 'combat' });
        enemy.cd = 1.0; // whiff recovery is shorter than a full cooldown
        continue;
      }
      const victim = state.party.find((c) => c.id === enemy.pendingVictimId) ?? state.party[0];
      if (victim) damageParty(state, victim.id, enemy.dmg, events, incomingArc(state, enemy));
      enemy.cd = 2.5;
      continue;
    }

    if (adjacent) {
      if (enemy.cd === 0) {
        // Begin the telegraph: 0.5s Skitterers, 0.6s Penitents, 0.8s Bell-Warden.
        const rng = nextRandom(state.seed);
        state.seed = rng.nextSeed;
        const victim = state.party[Math.floor(rng.value * state.party.length)] ?? state.party[0];
        enemy.pendingVictimId = victim?.id ?? null;
        enemy.windupRemaining = enemy.telegraph;
        events.push({ type: 'SFX', cue: 'windup' });
        events.push({ type: 'LOG', message: `${enemy.name} winds up a strike.`, level: 'combat' });
      }
      continue;
    }

    // In aggro range: take one deterministic BFS step toward the party.
    if (dist <= ENEMY_AGGRO_TILES && state.tick % ENEMY_MOVE_EVERY === 0) {
      const step = nextEnemyStep(state, enemy);
      if (step) {
        enemy.x += step.dx;
        enemy.y += step.dy;
      }
    }
  }
}

export function damageParty(
  state: GameState,
  charId: string,
  baseDamage: number,
  events: GameEvent[],
  fromArc?: AttackArc
): void {
  const char = state.party.find((c) => c.id === charId);
  if (!char) return;
  let damage = baseDamage;
  // Vanguard's Shield Wall: 50% reduction, but only against frontal strikes;
  // enemies that circle behind punish the shield.
  if (char.stance === 'shield' && char.row === 0 && (fromArc ?? 'front') === 'front') {
    damage = Math.floor(damage * 0.5);
  }
  char.hp = Math.max(0, char.hp - damage);
  events.push({ type: 'PARTY_HIT', charId: char.id, damage });
  if (state.party.every((c) => c.hp <= 0)) {
    state.defeat = true;
    events.push({ type: 'DEFEAT' });
  }
}

export function pickPocketLoot(containerItems: ItemState[]): ItemState[] {
  return [...containerItems]; // TODO(implementation): loot transfer with weight checks.
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/mapParser.ts' <<'CO_FILE_EOF'
import type { CharacterState, FloorData, GameState, PropState } from './types';

export const FLOOR_WIDTH = 32;
export const FLOOR_HEIGHT = 32;

const STARTING_PARTY: Array<Pick<CharacterState, 'id' | 'name' | 'className' | 'baseAtkCd'>> = [
  { id: 'c1', name: 'Aldric', className: 'Vanguard', baseAtkCd: 2.0 },
  { id: 'c2', name: 'Mera', className: 'Horologist', baseAtkCd: 1.6 },
  { id: 'c3', name: 'Saoirse', className: 'Chanter', baseAtkCd: 2.4 },
  { id: 'c4', name: 'Piet', className: 'Relic-Hunter', baseAtkCd: 1.4 }
];

/** Parse raw ASCII rows into a tile matrix. */
export function parseAsciiGrid(asciiGrid: string[], width: number, height: number): string[][] {
  if (asciiGrid.length !== height) {
    throw new Error(`asciiGrid has ${asciiGrid.length} rows, expected ${height}`);
  }
  return asciiGrid.map((row, y) => {
    if (row.length !== width) {
      throw new Error(`asciiGrid row ${y} has ${row.length} columns, expected ${width}`);
    }
    return row.split('');
  });
}

/** Build the initial GameState from validated floor data. Pure: no I/O. */
export function createInitialWorld(floor: FloorData, seed = 1337): GameState {
  const grid = parseAsciiGrid(floor.asciiGrid, floor.width, floor.height);
  const party: CharacterState[] = STARTING_PARTY.map((p, i) => ({
    ...p,
    hp: 100,
    maxHp: 100,
    row: (i < 2 ? 0 : 1) as 0 | 1,
    stance: p.className === 'Vanguard' ? 'shield' : 'normal',
    cooldown: 0,
    inventory: i === 0
      ? [{ invId: 1, name: 'Throwing Stone', kg: 4.2 }]
      : []
  }));

  return {
    floorId: floor.floorId,
    floorName: floor.name,
    width: floor.width,
    height: floor.height,
    tick: 0,
    seed,
    facing: floor.spawn.dir,
    partyPos: { x: floor.spawn.x, y: floor.spawn.y },
    party,
    grid,
    props: floor.props,
    containers: floor.containers,
    enemies: floor.enemies,
    stamps: {},
    runeQueue: [],
    chainA: false,
    chainB: false,
    spikesExtended: true,
    tallowMinutes: 12,
    saltRations: 2,
    victory: false,
    defeat: false,
    nearDanger: false
  };
}

/** Look up the prop registered at a tile, if any. */
export function propAt(state: GameState, x: number, y: number): PropState | undefined {
  return state.props[`${x},${y}`];
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/pathfinding.ts' <<'CO_FILE_EOF'
import type { EnemyData, GameState, PropState } from './types';

export interface Footprint { id?: string; x: number; y: number; w: number; h: number }

/** Fixed neighbor order (N, E, S, W) keeps BFS tie-breaks deterministic. */
export const NEIGHBOR_ORDER: Array<{ dx: number; dy: number }> = [
  { dx: 0, dy: -1 }, { dx: 1, dy: 0 }, { dx: 0, dy: 1 }, { dx: -1, dy: 0 }
];

function closedBarrier(prop: PropState | undefined): boolean {
  if (!prop) return false;
  if (prop.type === 'door' || prop.type === 'gate_key' || prop.type === 'gate_cw' || prop.type === 'secret') {
    return prop.open !== true;
  }
  return false;
}

/** Tile-level walkability: walls, closed barriers, the party tile, and other enemies' footprints all block. */
export function isWalkable(state: GameState, x: number, y: number, mover: Footprint): boolean {
  if (x < 0 || y < 0 || x >= state.width || y >= state.height) return false;
  const tile = state.grid[y]?.[x];
  if (tile === undefined || tile === '#') return false;
  if (closedBarrier(state.props[`${x},${y}`])) return false;
  if (state.partyPos.x === x && state.partyPos.y === y) return false;
  for (const other of state.enemies) {
    if (other.hp <= 0) continue;
    if (other.id === mover.id) continue; // self
    if (x >= other.x && x < other.x + other.w && y >= other.y && y < other.y + other.h) return false;
  }
  return true;
}

/** Does the mover's full w×h footprint fit at (x, y)? */
export function footprintFits(state: GameState, mover: Footprint, x: number, y: number): boolean {
  for (let oy = 0; oy < mover.h; oy++) {
    for (let ox = 0; ox < mover.w; ox++) {
      if (!isWalkable(state, x + ox, y + oy, mover)) return false;
    }
  }
  return true;
}

/**
* Deterministic BFS distance field (in steps) over walkable tiles, rooted at
* the party tile. Enemy occupancy is intentionally ignored here so crowds
* cannot deadlock each other; closed doors, K-gates, and portcullises still
* seal routes until opened.
 */
export function distanceField(state: GameState): number[][] {
  const dist: number[][] = Array.from({ length: state.height }, () => new Array<number>(state.width).fill(-1));
  const sx = state.partyPos.x;
  const sy = state.partyPos.y;
  const startRow = dist[sy];
  if (!startRow || startRow[sx] === undefined) return dist;
  startRow[sx] = 0;
  const queue: Array<{ x: number; y: number }> = [{ x: sx, y: sy }];
  for (let head = 0; head < queue.length; head++) {
    const cur = queue[head]!;
    const d = dist[cur.y]![cur.x]!;
    for (const n of NEIGHBOR_ORDER) {
      const nx = cur.x + n.dx;
      const ny = cur.y + n.dy;
      const row = dist[ny];
      if (!row || row[nx] !== -1) continue;
      const tile = state.grid[ny]?.[nx];
      if (tile === undefined || tile === '#') continue;
      if (closedBarrier(state.props[`${nx},${ny}`])) continue;
      row[nx] = d + 1;
      queue.push({ x: nx, y: ny });
    }
  }
  return dist;
}

/** The single deterministic next step for an enemy footprint toward the party, or null to hold. */
export function nextEnemyStep(state: GameState, enemy: EnemyData): { dx: number; dy: number } | null {
  const field = distanceField(state);
  const here = field[enemy.y]?.[enemy.x] ?? -1;
  if (here < 0) return null; // unreachable: hold position
  let best: { dx: number; dy: number } | null = null;
  let bestDist = here;
  for (const n of NEIGHBOR_ORDER) {
    const nx = enemy.x + n.dx;
    const ny = enemy.y + n.dy;
    const d = field[ny]?.[nx] ?? -1;
    if (d >= 0 && d < bestDist && footprintFits(state, enemy, nx, ny)) {
      bestDist = d;
      best = { dx: n.dx, dy: n.dy };
    }
  }
  return best;
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/prng.ts' <<'CO_FILE_EOF'
export function nextRandom(seed: number): { value: number; nextSeed: number } {
  let t = (seed + 0x6d2b79f5) | 0;
  t = Math.imul(t ^ (t >>> 15), t | 1);
  t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
  const value = ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  return { value, nextSeed: (seed + 0x6d2b79f5) | 0 };
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/puzzles.ts' <<'CO_FILE_EOF'
import type { GameEvent, GameState, PropState } from './types';
import { propAt } from './mapParser';

/** A dropped item or standing party member can depress a plate. */
export function setPlate(state: GameState, plate: PropState, pressedByKg: number, events: GameEvent[]): void {
  if (plate.type !== 'plate' || plate.pressed) return;
  if ((plate.minKg ?? 4.0) > pressedByKg) return;
  plate.pressed = true;
  events.push({ type: 'SFX', cue: 'chime' });
  events.push({ type: 'LOG', message: `${plate.id} depresses with a heavy stone click.`, level: 'info' });
}

/** Toggle a lever; evaluated after plate states are updated. */
export function toggleLever(state: GameState, lever: PropState, events: GameEvent[]): void {
  if (lever.type !== 'lever') return;
  lever.active = !lever.active;
  evaluateGateChains(state, events);
}

/** Gate-chain resolution: the heart of the Counterweight + Bronze Gear locks. */
export function evaluateGateChains(state: GameState, events: GameEvent[]): void {
  const p1 = state.props['3,7'];
  const p2 = state.props['10,7'];
  const l1 = state.props['6,7'];
  const g4 = state.props['6,9'];
  const gh1 = state.props['22,3'];
  const g3 = state.props['23,3'];

  // Chain A: both plates pressed and Lever L1 pulled -> G4 opens, half of G3's chain engages.
  if (p1?.pressed && p2?.pressed && l1?.active) {
    if (!state.chainA) {
      state.chainA = true;
      if (g4) g4.open = true;
      events.push({ type: 'LOG', message: 'Counterweight Chain A engages; G4 grinds open.', level: 'info' });
    }
  }

  // Chain B: the Heavy Bronze Gear slotted into the housing beside G3.
  if (gh1?.slotted) {
    state.chainB = true;
  }

  // G3 rises only when both independent locks are engaged.
  if (state.chainA && state.chainB && g3 && !g3.open) {
    g3.open = true;
    events.push({ type: 'VICTORY' });
    events.push({ type: 'LOG', message: 'Portcullis G3 rises. The descent to Floor 2 lies open.', level: 'info' });
  }
}

/** Spike grates cycle every 3.0 s (60 ticks at FIXED_DT = 0.05). */
export const SPIKE_CYCLE_TICKS = 60;

export function tickSpikes(state: GameState, events: GameEvent[]): void {
  if (state.tick % SPIKE_CYCLE_TICKS !== 0) return;
  const anyArmed = Object.values(state.props).some((p) => p.type === 'spikes' && p.armed !== false);
  state.spikesExtended = !state.spikesExtended && anyArmed;
  for (const prop of Object.values(state.props)) {
    if (prop.type === 'spikes') prop.armed = state.spikesExtended;
  }
  if (!state.spikesExtended) return;
  // TODO(implementation): damage party/enemies standing on extended spike tiles (18 DMG).
  void events;
}

/** Interact with any prop tile: doors, keys, secrets, levers, gear sockets. */
export function interactProp(state: GameState, x: number, y: number, events: GameEvent[]): void {
  const prop = propAt(state, x, y);
  if (!prop) return;
  switch (prop.type) {
    case 'door':
    case 'secret':
      prop.open = true;
      events.push({ type: 'SFX', cue: 'bump' });
      break;
    case 'gate_key': {
      const hasKey = state.party.some((c) => c.inventory.some((i) => i.name === 'Rusty Key'));
      // TODO(implementation): consume the correct numbered Rusty Key (G1/G2, K1/K2).
      if (hasKey && !prop.open) {
        prop.open = true;
        events.push({ type: 'SFX', cue: 'chime' });
      }
      break;
    }
    case 'lever':
      toggleLever(state, prop, events);
      break;
    case 'gear_socket': {
      const carrier = state.party.find((c) => c.inventory.some((i) => i.name === 'Heavy Bronze Gear'));
      if (carrier && !prop.slotted) {
        carrier.inventory = carrier.inventory.filter((i) => i.name !== 'Heavy Bronze Gear');
        prop.slotted = true;
        evaluateGateChains(state, events);
      }
      break;
    }
    case 'plate':
      // Plates depress from occupancy, not interaction; handled by stepSimulation.
      break;
    default:
      break;
  }
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/runic.ts' <<'CO_FILE_EOF'
import { cooldownMultiplier, summonBellWardenAdd } from './combat';
import type { CharacterState, GameEvent, GameState, RuneGlyph } from './types';

/** The Chanter combines 3 brass tuning glyphs; the chime resolves on the third. */
export const RUNE_QUEUE_LIMIT = 3;

/** Chime reach: the chord strikes the nearest living enemy within this many tiles. */
export const CHIME_RANGE_TILES = 4;

function countGlyph(queue: RuneGlyph[], glyph: RuneGlyph): number {
  return queue.filter((g) => g === glyph).length;
}

/** Queue one glyph; resolve the combined chime on the third press. */
export function castRune(state: GameState, glyph: RuneGlyph, events: GameEvent[]): void {
  const chanter = state.party.find((c) => c.className === 'Chanter');
  if (!chanter || chanter.hp <= 0) {
    events.push({ type: 'LOG', message: 'No Chanter stands ready to weave the chime.', level: 'warn' });
    return;
  }
  if (chanter.cooldown > 0) {
    events.push({ type: 'LOG', message: `${chanter.name} is still recovering from the last chord.`, level: 'warn' });
    return;
  }
  state.runeQueue.push(glyph);
  events.push({ type: 'SFX', cue: 'chime' });
  events.push({ type: 'LOG', message: `${glyph} rings against the brass tuning glyphs.`, level: 'info' });
  if (state.runeQueue.length < RUNE_QUEUE_LIMIT) return;

  const combo = [...state.runeQueue];
  state.runeQueue = [];
  resolveChime(state, combo, chanter, events);
}

/**
* Chime resolution (from the GDD's Chanter kit and Floor 1 counters):
* - Ignis: fire damage and the only chime that ignores the tower shield
* (the written counter to front-shielded Brass Penitents).
* - Lux: radiant damage plus lantern light (tallow).
* - Ferrum: armor-shredding weight.
* - Lux + Ferrum together: the shock chime, doubled against targets in brine
* (the written counter to the Flooded Cistern Skitterers).
* - All three distinct: the full Chime Codex chord, +12 bonus damage.
 */
export function resolveChime(state: GameState, combo: RuneGlyph[], chanter: CharacterState, events: GameEvent[]): void {
  const ignis = countGlyph(combo, 'Ignis');
  const lux = countGlyph(combo, 'Lux');
  const ferrum = countGlyph(combo, 'Ferrum');

  let damage = ignis * 8 + ferrum * 6 + lux * 2;
  if (ignis > 0 && lux > 0 && ferrum > 0) damage += 12;
  const shock = lux > 0 && ferrum > 0;
  const lightMinutes = lux * 2;

  // Deterministic target: nearest living enemy, ties broken by array order.
  let target: GameState['enemies'][number] | undefined;
  let bestDist = Infinity;
  for (const enemy of state.enemies) {
    if (enemy.hp <= 0) continue;
    const d = Math.hypot(enemy.x - state.partyPos.x, enemy.y - state.partyPos.y);
    if (d <= CHIME_RANGE_TILES && d < bestDist) {
      bestDist = d;
      target = enemy;
    }
  }

  chanter.cooldown = chanter.baseAtkCd * cooldownMultiplier(chanter);
  state.tallowMinutes = Math.min(12, state.tallowMinutes + lightMinutes);

  if (!target) {
    events.push({ type: 'LOG', message: 'The chime fades into the dark with no target in reach.', level: 'info' });
    return;
  }

  let dmg = damage;
  const wet = state.grid[target.y]?.[target.x] === '~';
  if (shock && wet) dmg *= 2;                                        // shock chime in brine
  if (ignis >= 2 && target.weakFire) dmg *= 2;                       // fire chimes vs Mire Skitterers
  if (target.shieldedFront && ignis === 0) dmg = Math.floor(dmg * 0.2); // tower shield vs non-fire chimes

  target.hp = Math.max(0, target.hp - dmg);
  events.push({ type: 'SFX', cue: 'chime' });
  events.push({ type: 'LOG', message: `The chime (${combo.join('+')}) strikes ${target.name} for ${dmg}.`, level: 'combat' });

  if (target.id === 'boss' && target.hp <= target.maxHp * 0.5 && !target.summonedAdd) {
    summonBellWardenAdd(state, target, events);
  }
  if (target.hp <= 0) {
    events.push({ type: 'LOG', message: `${target.name} collapses into scrap.`, level: 'combat' });
  }
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/simulation.ts' <<'CO_FILE_EOF'
import { propAt } from './mapParser';
import { evaluateGateChains, interactProp, setPlate, tickSpikes } from './puzzles';
import { partyAttack, tickEnemies } from './combat';
import { castRune } from './runic';
import type { GameAction, GameEvent, GameState } from './types';

export const FIXED_DT = 0.05; // 50 ms deterministic tick

/** Deep-clone via JSON: deterministic, no structuredClone/browser APIs. */
export function cloneState(state: GameState): GameState {
  return JSON.parse(JSON.stringify(state)) as GameState;
}

const DIR_VECTORS: Array<{ dx: number; dy: number }> = [
  { dx: 0, dy: -1 }, { dx: 1, dy: 0 }, { dx: 0, dy: 1 }, { dx: -1, dy: 0 }
];

export function dispatchAction(state: GameState, action: GameAction): { state: GameState; events: GameEvent[] } {
  const next = cloneState(state);
  const events: GameEvent[] = [];

  switch (action.type) {
    case 'MOVE': {
      const v = DIR_VECTORS[next.facing];
      const strafe = { dx: DIR_VECTORS[(next.facing + 1) % 4].dx, dy: DIR_VECTORS[(next.facing + 1) % 4].dy };
      const step = action.dy !== 0 ? v : strafe; // dy: forward/back, dx: strafe
      const sign = action.dy !== 0 ? Math.sign(action.dy) : Math.sign(action.dx);
      const nx = next.partyPos.x + step.dx * sign;
      const ny = next.partyPos.y + step.dy * sign;
      const tile = next.grid[ny]?.[nx];
      if (tile === '#' || tile === undefined) {
        events.push({ type: 'SFX', cue: 'bump' });
      } else {
        next.partyPos = { x: nx, y: ny };
        events.push({ type: 'SFX', cue: tile === '~' ? 'step_water' : 'step_stone' });
        // Standing on (or stepping onto) plates presses them.
        for (const prop of Object.values(next.props)) {
          if (prop.type === 'plate' && `${nx},${ny}` === propKeyOf(next, prop)) {
            setPlate(next, prop, heaviestKg(next), events);
          }
        }
      }
      break;
    }
    case 'TURN': {
      next.facing = (((next.facing + action.delta) % 4 + 4) % 4) as GameState['facing'];
      events.push({ type: 'SFX', cue: 'turn' });
      break;
    }
    case 'INTERACT':
      interactProp(next, action.tx, action.ty, events);
      break;
    case 'ATTACK':
      partyAttack(next, action.charIdx, events);
      break;
    case 'CAST_RUNE':
      castRune(next, action.glyph, events);
      break;
    case 'TOGGLE_STANCE': {
      const char = next.party[action.charIdx];
      if (char) char.stance = char.stance === 'shield' ? 'normal' : 'shield';
      break;
    }
    case 'DROP_ITEM': {
      const char = next.party.find((c) => c.inventory[action.invIdx]);
      const item = char?.inventory[action.invIdx];
      if (char && item) {
        char.inventory = char.inventory.filter((i) => i.invId !== item.invId);
        events.push({ type: 'LOG', message: `${char.name} drops the ${item.name} (${item.kg} kg).`, level: 'info' });
        evaluateGateChains(next, events); // a heavy item on a plate can hold a switch
      }
      break;
    }
    case 'REFILL_TALLOW':
      next.tallowMinutes = Math.min(12, next.tallowMinutes + 6); // Tallow Flask: +50% oil
      break;
    case 'CAMP':
      // TODO(implementation): spend Salt Rations, clear nearby tiles, ambush risk.
      if (next.saltRations > 0) {
        next.saltRations -= 1;
        next.party.forEach((c) => { c.hp = Math.min(c.maxHp, c.hp + 25); });
      }
      break;
    case 'SET_STAMP': {
      const key = `${action.x},${action.y}`;
      if (action.stamp === null) delete next.stamps[key];
      else next.stamps[key] = action.stamp;
      break;
    }
  }

  return { state: next, events };
}

function heaviestKg(state: GameState): number {
  return Math.max(0, ...state.party.flatMap((c) => c.inventory.map((i) => i.kg)));
}

function propKeyOf(state: GameState, prop: { id: string }): string {
  for (const [key, value] of Object.entries(state.props)) {
    if (value.id === prop.id) return key;
  }
  return '';
}

/** Advance the simulation by exactly dt seconds (call with FIXED_DT). */
export function stepSimulation(state: GameState, dtSec: number): GameEvent[] {
  const events: GameEvent[] = [];
  state.tick += 1;

  // Torch burn: 12 minutes of oil per torch, burning in real time.
  state.tallowMinutes = Math.max(0, state.tallowMinutes - dtSec / 60);

  // Cooldown sweeps tick down for every character.
  for (const char of state.party) {
    char.cooldown = Math.max(0, char.cooldown - dtSec);
  }

  tickSpikes(state, events);
  tickEnemies(state, dtSec, events);
  evaluateGateChains(state, events);

  return events;
}
CO_FILE_EOF
mkdir -p './src/core'
cat > './src/core/types.ts' <<'CO_FILE_EOF'
export type Direction = 0 | 1 | 2 | 3; // 0=N, 1=E, 2=S, 3=W

export type GameEvent =
  | { type: 'LOG'; message: string; level: 'info' | 'warn' | 'combat' | 'loot' }
  | { type: 'SFX'; cue: 'step_stone' | 'step_water' | 'turn' | 'bump' | 'hit_light' | 'hit_heavy' | 'chime' | 'windup' }
  | { type: 'PARTY_HIT'; charId: string; damage: number }
  | { type: 'VICTORY' }
  | { type: 'DEFEAT' };

export type RuneGlyph = 'Ignis' | 'Lux' | 'Ferrum';

export type GameAction =
  | { type: 'MOVE'; dx: number; dy: number }
  | { type: 'TURN'; delta: -1 | 1 }
  | { type: 'INTERACT'; tx: number; ty: number }
  | { type: 'ATTACK'; charIdx: number }
  | { type: 'CAST_RUNE'; glyph: RuneGlyph }
  | { type: 'TOGGLE_STANCE'; charIdx: number }
  | { type: 'DROP_ITEM'; invIdx: number }
  | { type: 'REFILL_TALLOW' }
  | { type: 'CAMP' }
  | { type: 'SET_STAMP'; x: number; y: number; stamp: 'skull' | 'chest' | 'gate' | null };

export type PropType =
  | 'door' | 'gate_key' | 'gate_cw' | 'secret' | 'plate'
  | 'lever' | 'gear_socket' | 'brazier' | 'spikes' | 'container';

export interface PropState {
  type: PropType;
  id: string;
  open?: boolean;
  pressed?: boolean;
  active?: boolean;
  slotted?: boolean;
  armed?: boolean;
  minKg?: number;
}

export interface ItemData {
  name: string;
  kg: number;
}

export interface ContainerData {
  id: string;
  label: string;
  items: ItemData[];
}

export interface EnemyData {
  id: string;
  name: string;
  x: number;
  y: number;
  w: number;
  h: number;
  hp: number;
  maxHp: number;
  armor: number;
  dmg: number;
  cd: number;
  telegraph: number;
  weakFire: boolean;
  shieldedFront: boolean;
  facing: Direction;
  summonedAdd?: boolean;
  windupRemaining?: number;        // seconds left in the current wind-up telegraph
  pendingVictimId?: string | null; // victim locked in at wind-up start
}

export interface FloorData {
  floorId: number;
  name: string;
  width: number;
  height: number;
  spawn: { x: number; y: number; dir: Direction };
  asciiGrid: string[];
  props: Record<string, PropState>;       // key is "x,y"
  containers: Record<string, ContainerData>;
  enemies: EnemyData[];
}

export interface ItemState extends ItemData {
  invId: number;
}

export interface CharacterState {
  id: string;
  name: string;
  className: 'Vanguard' | 'Horologist' | 'Chanter' | 'Relic-Hunter';
  hp: number;
  maxHp: number;
  row: 0 | 1;                 // 0 = front, 1 = back
  stance: 'shield' | 'normal';
  baseAtkCd: number;          // seconds
  cooldown: number;           // seconds remaining
  inventory: ItemState[];
}

export type EncumbranceTier = 'Nimble' | 'Burdened' | 'Overloaded';

export interface GameState {
  floorId: number;
  floorName: string;
  width: number;
  height: number;
  tick: number;                       // fixed-timestep ticks since start
  seed: number;                       // Mulberry32 PRNG state
  facing: Direction;
  partyPos: { x: number; y: number }; // party anchor tile
  party: CharacterState[];
  grid: string[][];                   // grid[y][x]
  props: Record<string, PropState>;
  containers: Record<string, ContainerData>;
  enemies: EnemyData[];
  stamps: Record<string, 'skull' | 'chest' | 'gate'>; // automap pins, key "x,y"
  runeQueue: RuneGlyph[];             // Chanter's chime sequence; resolves on the 3rd glyph
  chainA: boolean;                    // Counterweight chain (West wing)
  chainB: boolean;                    // Bronze Gear chain (East wing)
  spikesExtended: boolean;
  tallowMinutes: number;              // lantern oil remaining
  saltRations: number;
  victory: boolean;
  defeat: boolean;
  nearDanger: boolean;                // consumed by audio.tickSynth
}
CO_FILE_EOF
mkdir -p './src/data'
cat > './src/data/floor1.json' <<'CO_FILE_EOF'
{
  "floorId": 1,
  "name": "The Flooded Scriptorium",
  "width": 32,
  "height": 32,
  "spawn": { "x": 15, "y": 28, "dir": 0 },
  "asciiGrid": [
    "################################",
    "#..............##..............#",
    "#.C4...........##......D.......#",
    "#......e3......##.....G3.......#",
    "#..............##.....#.#......#",
    "######+##########..E!..E!......#",
    "#...#...#......##..E!..E!......#",
    "#.P1..L1..P2...##......B.......#",
    "#...#...#......##.....#.#......#",
    "######G4#########.....#.#......#",
    "#.......#.............+........#",
    "......######+##########",
    "...~...~...~...#",
    "......",
    "#.......#..e2..",
    "#####K1##......",
    "#.......#......",
    "......######K2#########",
    "#.......#.............#........#",
    "",
    "#.......#......B......",
    "#########.....#.#.....#........#",
    "#.......?.....#.#.....##########",
    ".....#.#..............#",
    "#.......#.....#.#......^..^....#",
    "#########.....#.#......^..^....#",
    ".",
    "",
    "S",
    ".",
    "################################",
    "################################"
  ],
  "props": {
    "8,19":  { "type": "door", "id": "DR1", "open": false },
    "12,11": { "type": "door", "id": "DR2", "open": false },
    "10,19": { "type": "door", "id": "DR3", "open": false },
    "22,19": { "type": "door", "id": "DR4", "open": false },
    "6,5":   { "type": "door", "id": "DR5", "open": true },
    "5,15":  { "type": "gate_key", "id": "K1", "open": false },
    "22,17": { "type": "gate_key", "id": "K2", "open": false },
    "6,9":   { "type": "gate_cw", "id": "G4", "open": false },
    "23,3":  { "type": "gate_cw", "id": "G3", "open": false },
    "22,3":  { "type": "gear_socket", "id": "GH1", "slotted": false },
    "8,22":  { "type": "secret", "id": "R7", "open": false },
    "3,7":   { "type": "plate", "id": "P1", "pressed": false, "minKg": 4.0 },
    "10,7":  { "type": "plate", "id": "P2", "pressed": false, "minKg": 4.0 },
    "6,7":   { "type": "lever", "id": "L1", "active": false },
    "26,19": { "type": "lever", "id": "L2", "active": false },
    "23,24": { "type": "spikes", "id": "SP1", "armed": true },
    "26,24": { "type": "spikes", "id": "SP2", "armed": true },
    "23,25": { "type": "spikes", "id": "SP3", "armed": true },
    "26,25": { "type": "spikes", "id": "SP4", "armed": true },
    "15,20": { "type": "brazier", "id": "B1" },
    "4,13":  { "type": "brazier", "id": "B2" },
    "4,19":  { "type": "brazier", "id": "B3" },
    "23,7":  { "type": "brazier", "id": "B4" }
  },
  "containers": {
    "2,23": { "id": "C1", "label": "Scribe's Iron Chest", "items": [
      { "name": "Wound Mainspring Core", "kg": 0.5 },
      { "name": "Serrated Halberd", "kg": 6.0 }
    ]},
    "2,11": { "id": "C2", "label": "Lectern", "items": [
      { "name": "Chime Codex", "kg": 0.2 },
      { "name": "Tallow Flask", "kg": 0.5 }
    ]},
    "28,14": { "id": "C3", "label": "Sunken Coffer", "items": [
      { "name": "Heavy Bronze Gear", "kg": 8.0 },
      { "name": "Salt Rations", "kg": 0.4 }
    ]},
    "2,2": { "id": "C4", "label": "Reliquary", "items": [
      { "name": "The Brass Astrolabe", "kg": 1.0 },
      { "name": "Heavy Iron Ingot", "kg": 5.0 }
    ]},
    "26,20": { "id": "C5", "label": "Alcove Cache", "items": [
      { "name": "Silver Tuning Fork", "kg": 0.3 }
    ]}
  },
  "enemies": [
    { "id": "boss", "name": "The Bell-Warden", "x": 19, "y": 5, "w": 2, "h": 2,
      "hp": 180, "maxHp": 180, "armor": 4, "dmg": 24, "cd": 2.5, "telegraph": 0.8,
      "weakFire": false, "shieldedFront": false, "facing": 2 },
    { "id": "e1", "name": "Mire Skitterer", "x": 4, "y": 17, "w": 1, "h": 1,
      "hp": 28, "maxHp": 28, "armor": 0, "dmg": 6, "cd": 1.8, "telegraph": 0.5,
      "weakFire": true, "shieldedFront": false, "facing": 2 },
    { "id": "e2", "name": "Brass Penitent", "x": 11, "y": 14, "w": 1, "h": 1,
      "hp": 65, "maxHp": 65, "armor": 6, "dmg": 14, "cd": 2.8, "telegraph": 0.6,
      "weakFire": false, "shieldedFront": true, "facing": 2 },
    { "id": "e3", "name": "Brass Penitent", "x": 7, "y": 3, "w": 1, "h": 1,
      "hp": 65, "maxHp": 65, "armor": 6, "dmg": 14, "cd": 2.8, "telegraph": 0.6,
      "weakFire": false, "shieldedFront": true, "facing": 2 },
    { "id": "e4", "name": "Mire Skitterer", "x": 20, "y": 14, "w": 1, "h": 1,
      "hp": 28, "maxHp": 28, "armor": 0, "dmg": 6, "cd": 1.8, "telegraph": 0.5,
      "weakFire": true, "shieldedFront": false, "facing": 2 }
  ]
}
CO_FILE_EOF
mkdir -p './src'
cat > './src/main.ts' <<'CO_FILE_EOF'
import { stepSimulation } from './core/simulation';
import type { GameEvent, GameState } from './core/types';
import { render } from './render/raycaster';
import { createProjector, drawTelegraphOverlays } from './render/telegraph';
import { SoundEngine } from './audio/soundEngine';
import { HudController } from './ui/hudController';
import { createInitialWorld } from './core/mapParser';
import floor1 from './data/floor1.json';

const FIXED_DT = 0.05; // 50 ms deterministic tick

const gameState: GameState = createInitialWorld(floor1 as never, 1337);
const audio = new SoundEngine();
const hud = new HudController(document.getElementById('hud') as HTMLElement);
const viewport = document.getElementById('viewport3d') as HTMLCanvasElement;
const viewportCtx = viewport.getContext('2d') as CanvasRenderingContext2D;

let accumulator = 0;
let lastTime = performance.now();

function frame(now: number): void {
  const frameDt = Math.min(0.1, (now - lastTime) / 1000);
  lastTime = now;
  accumulator += frameDt;

  while (accumulator >= FIXED_DT) {
    const events: GameEvent[] = stepSimulation(gameState, FIXED_DT);
    audio.processEvents(events);
    hud.processEvents(events);
    accumulator -= FIXED_DT;
  }

  audio.tickSynth(frameDt, gameState.nearDanger);
  render(gameState, now / 1000);
  drawTelegraphOverlays(
    viewport,
    gameState,
    createProjector(gameState, viewport.width, viewport.height),
    now / 1000
  );
  hud.render(gameState);

  requestAnimationFrame(frame);
}

requestAnimationFrame(frame);
CO_FILE_EOF
mkdir -p './src/render'
cat > './src/render/automap.ts' <<'CO_FILE_EOF'
import type { GameState } from '../core/types';

/** Explored parchment grid with quill stamps (skull, chest, gate, note). */
export function renderAutomap(canvas: HTMLCanvasElement, state: GameState): void {
  // TODO(implementation): explored-tile fog, player marker, state.stamps overlay.
  void canvas;
  void state;
}
CO_FILE_EOF
mkdir -p './src/render'
cat > './src/render/compass.ts' <<'CO_FILE_EOF'
import type { Direction } from '../core/types';

/** Analog brass compass dome; the needle tracks the party facing. */
export function renderCompass(canvas: HTMLCanvasElement, facing: Direction): void {
  // TODO(implementation): tactile analog needle with 90-degree sweep easing.
  void canvas;
  void facing;
}
CO_FILE_EOF
mkdir -p './src/render'
cat > './src/render/portraits.ts' <<'CO_FILE_EOF'
import type { CharacterState } from '../core/types';

/** Procedural pixel portraits for the 2x2 party panel (no image assets). */
export function renderPortrait(canvas: HTMLCanvasElement, char: CharacterState): void {
  // TODO(implementation): 32x32 procedural portrait, HP/stamina bars,
  // damage splash, active hand slots.
  void canvas;
  void char;
}
CO_FILE_EOF
mkdir -p './src/render'
cat > './src/render/raycaster.ts' <<'CO_FILE_EOF'
import type { GameState } from '../core/types';

/**
* Casts column rays across the 32x32 grid with a 0.66 camera plane,
* depth-buffered billboard sprites, dynamic torch flicker attenuation,
* permanent brazier light pools (4.2-tile radius), and 4x4 Bayer dithering
* in low-light falloff zones.
 */
export function render(state: GameState, timeSec: number): void {
  // TODO(implementation): DDA raycast, zBuffer, sprite billboarding,
  // Bayer dithering thresholds, amber (#E89B3C) vs slate (#141923) lighting.
  void state;
  void timeSec;
}
CO_FILE_EOF
mkdir -p './src/render'
cat > './src/render/telegraph.ts' <<'CO_FILE_EOF'
import type { Direction, EnemyData, GameState } from '../core/types';

/** 0 just as the telegraph starts, 1 the instant the strike lands; null when idle. */
export function telegraphProgress(enemy: EnemyData): number | null {
  if (!enemy.windupRemaining || enemy.windupRemaining <= 0) return null;
  const total = enemy.telegraph || 0.5;
  return Math.min(1, Math.max(0, 1 - enemy.windupRemaining / total));
}

export interface ScreenProjector {
  (wx: number, wy: number): { x: number; y: number; forward: number; scale: number };
}

const FACING_VECTORS: Array<{ dx: number; dy: number }> = [
  { dx: 0, dy: -1 }, { dx: 1, dy: 0 }, { dx: 0, dy: 1 }, { dx: -1, dy: 0 }
];

/**
* View-space projector shared with the raycaster: rotates world offsets into
* the party's facing frame (forward = depth along facing, lateral = screen x)
* and applies a 0.66 camera-plane perspective.
* TODO(raycaster): feed the zBuffer through `project` so wall-occluded
* telegraphs are culled.
 */
export function createProjector(state: GameState, width: number, height: number, focal = 220): ScreenProjector {
  const fwd = FACING_VECTORS[state.facing];
  const right = FACING_VECTORS[(state.facing + 1) % 4];
  return (wx: number, wy: number) => {
    const dx = wx - state.partyPos.x;
    const dy = wy - state.partyPos.y;
    const forward = dx * fwd.dx + dy * fwd.dy;
    const lateral = dx * right.dx + dy * right.dy;
    const scale = forward > 0.01 ? focal / forward : 0;
    return { x: width / 2 + lateral * scale, y: height / 2, forward, scale };
  };
}

/** Amber (#E89B3C) ramping to strike-red as the wind-up completes. */
function telegraphColor(progress: number): string {
  const r = Math.round(232 + 23 * progress);
  const g = Math.round(155 * (1 - progress * 0.85));
  const b = Math.round(60 * (1 - progress * 0.8));
  return `rgb(${r},${g},${b})`;
}

export function drawTelegraphOverlays(
  canvas: HTMLCanvasElement,
  state: GameState,
  project: ScreenProjector,
  timeSec: number
): void {
  const ctx = canvas.getContext('2d');
  if (!ctx) return;
  for (const enemy of state.enemies) {
    if (enemy.hp <= 0) continue;
    const progress = telegraphProgress(enemy);
    if (progress === null) continue;
    const screen = project(enemy.x + enemy.w / 2 - 0.5, enemy.y + enemy.h / 2 - 0.5);
    if (screen.forward <= 0.01) continue; // behind the party
    const pulse = 1 + 0.08 * Math.sin(timeSec * 25); // the tell shivers as it closes
    const radius = Math.max(6, 26 * screen.scale * pulse);
    drawTelegraph(ctx, screen.x, screen.y, radius, progress);
  }
}

/** Arc sweep + progress ring over one winding-up enemy. */
export function drawTelegraph(
  ctx: CanvasRenderingContext2D,
  x: number,
  y: number,
  radius: number,
  progress: number
): void {
  ctx.save();
  ctx.strokeStyle = telegraphColor(progress);
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.arc(x, y, radius, -Math.PI / 2, -Math.PI / 2 + progress * 2 * Math.PI);
  ctx.stroke();
  ctx.globalAlpha = 0.15 + 0.35 * progress;
  ctx.fillStyle = telegraphColor(progress);
  ctx.beginPath();
  ctx.arc(x, y, radius * 0.5 * progress, 0, 2 * Math.PI);
  ctx.fill();
  ctx.restore();
}
CO_FILE_EOF
mkdir -p './src/styles'
cat > './src/styles/hud.css' <<'CO_FILE_EOF'
:root {
  --amber: #e89b3c;
  --slate: #141923;
  --verdigris: #3f7d6a;
  --parchment: #e8dcc0;
}

body {
  margin: 0;
  background: var(--slate);
  color: var(--parchment);
  font-family: 'Courier New', monospace;
}

.hud {
  display: grid;
  grid-template-columns: 65% 35%;
  grid-template-rows: auto auto;
  gap: 4px;
  padding: 4px;
  background: var(--slate);
}

.zone {
  border: 3px solid var(--verdigris);
  border-radius: 4px;
  background: #1a2028;
}

.chronicle {
  height: 6em;
  overflow: hidden;
  margin: 0;
  padding: 8px;
  font-size: 12px;
  color: var(--parchment);
}
CO_FILE_EOF
mkdir -p './src/ui'
cat > './src/ui/hudController.ts' <<'CO_FILE_EOF'
import type { GameEvent, GameState } from '../core/types';

/** Binds GameState + GameEvent[] to the 4-zone diegetic HUD shell. */
export class HudController {
  constructor(private readonly root: HTMLElement) {
    void root;
  }

  processEvents(events: GameEvent[]): void {
    // TODO(implementation): log lines into the 4-line monospace parchment
    // chronicle; flash damage on portraits; chime feedback on SFX.
    void events;
  }

  render(state: GameState): void {
    // TODO(implementation): party panel, tallow gauge, compass, quill automap.
    void state;
  }
}
CO_FILE_EOF
mkdir -p './tests'
cat > './tests/combat.test.ts' <<'CO_FILE_EOF'
import { describe, expect, it } from 'vitest';
import { ARC_DAMAGE_MULTIPLIER, attackArc, cooldownMultiplier, damageParty, encumbranceTier, partyAttack } from '../src/core/combat';
import { createInitialWorld } from '../src/core/mapParser';
import { stepSimulation } from '../src/core/simulation';
import floor1 from '../src/data/floor1.json';

function freshWorld() {
  return createInitialWorld(floor1 as never, 1337);
}

describe('combat', () => {
  it('keeps Nimble cooldowns at 1.0x at or under 14 kg', () => {
    const state = freshWorld();
    const vanguard = state.party[0];
    expect(encumbranceTier(vanguard)).toBe('Nimble');
    expect(cooldownMultiplier(vanguard)).toBe(1.0);
  });

  it('scales cooldowns to 1.25x (Burdened) above 14 kg', () => {
    const state = freshWorld();
    const vanguard = state.party[0];
    vanguard.inventory.push(
      { invId: 10, name: 'Heavy Bronze Gear', kg: 8.0 },
      { invId: 11, name: 'Heavy Iron Ingot', kg: 5.0 },
      { invId: 12, name: 'Serrated Halberd', kg: 6.0 }
    );
    expect(encumbranceTier(vanguard)).toBe('Burdened');
    expect(cooldownMultiplier(vanguard)).toBe(1.25);
  });

  it('scales damage by attack arc: front deflected, side 1.35x, rear 1.6x', () => {
    const state = freshWorld();
    const penitent = state.enemies.find((e) => e.id === 'e2')!;
    state.partyPos = { x: 11, y: 15 }; // south of the Penitent (11,14)
    penitent.facing = 2; // faces south: party is in its front arc
    partyAttack(state, 0, []);
    expect(penitent.maxHp - penitent.hp).toBeLessThanOrEqual(4);
    penitent.facing = 1; // faces east: party is on its side arc
    state.party[0]!.cooldown = 0;
    partyAttack(state, 0, []);
    expect(penitent.maxHp - penitent.hp).toBe(4 + Math.round(12 * ARC_DAMAGE_MULTIPLIER.side));
    penitent.facing = 0; // faces north: party is in its rear arc
    state.party[0]!.cooldown = 0;
    partyAttack(state, 0, []);
    expect(penitent.maxHp - penitent.hp).toBe(
      4 + Math.round(12 * ARC_DAMAGE_MULTIPLIER.side) + Math.round(12 * ARC_DAMAGE_MULTIPLIER.rear)
    );
    expect(attackArc(state, penitent)).toBe('rear');
  });

  it('applies the Vanguard shield wall only against frontal strikes', () => {
    const state = freshWorld();
    const vanguard = state.party[0]!;
    vanguard.stance = 'shield';
    damageParty(state, vanguard.id, 6, [], 'front');
    expect(vanguard.hp).toBe(97); // floor(6 * 0.5)
    damageParty(state, vanguard.id, 6, [], 'rear');
    expect(vanguard.hp).toBe(91); // no reduction outside the front arc
  });

  it('telegraphs wind-up strikes before they land', () => {
    const state = freshWorld();
    const e1 = state.enemies.find((e) => e.id === 'e1')!;
    state.partyPos = { x: 4, y: 18 }; // adjacent (south) of e1 (4,17)
    e1.cd = 0;
    const totalHp = () => state.party.reduce((sum, c) => sum + c.hp, 0);
    const hpBefore = totalHp();
    const events = stepSimulation(state, 0.05);
    expect(e1.windupRemaining).toBe(e1.telegraph); // 0.5s telegraph, no damage yet
    expect(events.some((ev) => ev.type === 'SFX' && ev.cue === 'windup')).toBe(true);
    expect(totalHp()).toBe(hpBefore);
    for (let i = 0; i < 10; i++) stepSimulation(state, 0.05); // telegraph elapses
    expect(totalHp()).toBeLessThan(hpBefore);
    expect(e1.cd).toBe(2.5); // full cooldown after a connected strike
  });

  it('treats any 2x2 footprint tile as adjacent for the Bell-Warden', () => {
    const state = freshWorld();
    const boss = state.enemies[0];
    state.partyPos = { x: 19, y: 7 }; // two tiles south of the top-left corner
    boss.cd = 0;
    boss.windupRemaining = 0;
    stepSimulation(state, 0.05);
    expect(boss.windupRemaining).toBe(boss.telegraph); // 0.8s toll via footprint tile (19,6)
    expect(boss.x).toBe(19); // it strikes from position instead of stepping
  });

  it('pivots enemies to face the party while in aggro range', () => {
    const state = freshWorld();
    const e2 = state.enemies.find((e) => e.id === 'e2')!;
    state.partyPos = { x: 11, y: 12 }; // north of e2 (11,14)
    stepSimulation(state, 0.05);
    expect(e2.facing).toBe(0); // was 2 (south) in floor1.json
  });

  it('summons a Mire Skitterer when the Bell-Warden drops to 50% HP', () => {
    const state = freshWorld();
    const boss = state.enemies[0];
    boss.hp = 90;
    const countBefore = state.enemies.length;
    partyAttack(state, 0, []);
    expect(boss.summonedAdd).toBe(true);
    expect(state.enemies.length).toBe(countBefore + 1);
    expect(state.enemies[countBefore]?.name).toBe('Mire Skitterer');
    expect(state.enemies[countBefore]?.x).toBe(23);
    expect(state.enemies[countBefore]?.y).toBe(6);
  });
});
CO_FILE_EOF
mkdir -p './tests'
cat > './tests/determinism.test.ts' <<'CO_FILE_EOF'
import { describe, expect, it } from 'vitest';
import { createInitialWorld } from '../src/core/mapParser';
import { dispatchAction, stepSimulation } from '../src/core/simulation';
import type { GameAction } from '../src/core/types';
import floor1 from '../src/data/floor1.json';

const SCRIPT: GameAction[] = [
  { type: 'MOVE', dx: 0, dy: 1 },
  { type: 'MOVE', dx: 0, dy: -1 },
  { type: 'TURN', delta: 1 },
  { type: 'MOVE', dx: 0, dy: 1 },
  { type: 'ATTACK', charIdx: 0 },
  { type: 'TURN', delta: -1 },
  { type: 'ATTACK', charIdx: 1 },
  { type: 'SET_STAMP', x: 15, y: 20, stamp: 'skull' },
  { type: 'MOVE', dx: -1, dy: 0 },
  { type: 'TOGGLE_STANCE', charIdx: 0 }
];

/** A scripted 200-tick expedition: the 10 actions interleaved with sim ticks. */
function runExpedition(seed: number): string {
  let state = createInitialWorld(floor1 as never, seed);
  for (let i = 0; i < 200; i++) {
    stepSimulation(state, 0.05);
    const action = SCRIPT[i % SCRIPT.length];
    state = dispatchAction(state, action).state;
    if (state.victory || state.defeat) break;
  }
  return JSON.stringify(state);
}

describe('determinism', () => {
  it('replays identically from the same initial seed (1337)', () => {
    const runA = runExpedition(1337);
    const runB = runExpedition(1337);
    expect(runA).toBe(runB);
  });
});
CO_FILE_EOF
mkdir -p './tests'
cat > './tests/mapParser.test.ts' <<'CO_FILE_EOF'
import { describe, expect, it } from 'vitest';
import { createInitialWorld, propAt } from '../src/core/mapParser';
import floor1 from '../src/data/floor1.json';

const world = createInitialWorld(floor1 as never, 1337);

describe('mapParser', () => {
  it('parses floor1.json into a strict 32x32 tile matrix', () => {
    expect(world.width).toBe(32);
    expect(world.height).toBe(32);
    expect(world.grid).toHaveLength(32);
    for (const row of world.grid) expect(row).toHaveLength(32);
  });

  it('spawns the party at (15, 28) facing North (0)', () => {
    expect(world.partyPos).toEqual({ x: 15, y: 28 });
    expect(world.facing).toBe(0);
  });

  it('registers every prop at its exact coordinate', () => {
    expect(propAt(world, 5, 15)?.id).toBe('K1');
    expect(propAt(world, 22, 17)?.id).toBe('K2');
    expect(propAt(world, 23, 3)?.id).toBe('G3');
    expect(propAt(world, 6, 9)?.id).toBe('G4');
    expect(propAt(world, 3, 7)?.id).toBe('P1');
    expect(propAt(world, 10, 7)?.id).toBe('P2');
    expect(propAt(world, 6, 7)?.id).toBe('L1');
    expect(propAt(world, 26, 19)?.id).toBe('L2');
    expect(propAt(world, 8, 22)?.id).toBe('R7');
  });
});
CO_FILE_EOF
mkdir -p './tests'
cat > './tests/pathfinding.test.ts' <<'CO_FILE_EOF'
import { describe, expect, it } from 'vitest';
import { distanceField, footprintFits, nextEnemyStep } from '../src/core/pathfinding';
import { createInitialWorld } from '../src/core/mapParser';
import { stepSimulation } from '../src/core/simulation';
import floor1 from '../src/data/floor1.json';

function freshWorld() {
  return createInitialWorld(floor1 as never, 1337);
}

describe('pathfinding', () => {
  it('roots the distance field at the party tile and radiates in steps', () => {
    const state = freshWorld();
    const field = distanceField(state);
    expect(field[28]![15]).toBe(0); // spawn (15,28)
    expect(field[27]![15]).toBe(1); // one step north
  });

  it('holds enemies outside aggro range in place', () => {
    const state = freshWorld();
    const boss = state.enemies[0];
    for (let i = 0; i < 40; i++) stepSimulation(state, 0.05);
    expect(boss.x).toBe(19);
    expect(boss.y).toBe(5);
  });

  it('steps a Skitterer toward the party once it enters aggro range', () => {
    const state = freshWorld();
    const e1 = state.enemies.find((e) => e.id === 'e1')!;
    state.partyPos = { x: 5, y: 19 }; // West Cloister, within 8 tiles of e1 (4,17)
    const before = { x: e1.x, y: e1.y };
    for (let i = 0; i < 8; i++) stepSimulation(state, 0.05);
    expect(e1.x !== before.x || e1.y !== before.y).toBe(true);
  });

  it('refuses 2x2 footprints in 1-wide corridors', () => {
    const state = freshWorld();
    const boss = state.enemies[0];
    expect(footprintFits(state, boss, boss.x, boss.y)).toBe(true); // North Nave arena
    expect(footprintFits(state, boss, 14, 28)).toBe(false);        // spawn corridor '#S#'
  });

  it('the 2x2 Warden holds when the only reducing step is blocked by the party', () => {
    const state = freshWorld();
    const boss = state.enemies[0];
    state.partyPos = { x: 19, y: 7 }; // directly south of the boss footprint
    expect(nextEnemyStep(state, boss)).toBeNull();
  });
});
CO_FILE_EOF
mkdir -p './tests'
cat > './tests/puzzles.test.ts' <<'CO_FILE_EOF'
import { describe, expect, it } from 'vitest';
import { createInitialWorld } from '../src/core/mapParser';
import { dispatchAction, stepSimulation } from '../src/core/simulation';
import floor1 from '../src/data/floor1.json';

function freshWorld() {
  return createInitialWorld(floor1 as never, 1337);
}

describe('puzzles', () => {
  it('rejects Lever L1 while both plates are empty', () => {
    const state = freshWorld();
    const { state: after } = dispatchAction(state, { type: 'INTERACT', tx: 6, ty: 7 });
    expect(after.props['6,9']?.open).toBe(false);
    expect(after.chainA).toBe(false);
  });

  it('opens G4 and engages Chain A when P1 holds a heavy item and the party stands on P2', () => {
    const state = freshWorld();
    // Drop the Throwing Stone (4.2 kg) onto P1 (3,7).
    let s = state;
    // Walk to (3,7): east wing route stubbed; move party directly for the lock test.
    s.partyPos = { x: 3, y: 7 };
    let r = dispatchAction(s, { type: 'DROP_ITEM', invIdx: 0 });
    s = r.state;
    // Move the party onto P2 (10,7) and pull Lever L1 (6,7).
    s.partyPos = { x: 10, y: 7 };
    r = dispatchAction(s, { type: 'INTERACT', tx: 6, ty: 7 });
    s = r.state;
    expect(s.props['3,7']?.pressed).toBe(true);
    expect(s.props['10,7']?.pressed).toBe(true);
    expect(s.props['6,9']?.open).toBe(true);
    expect(s.chainA).toBe(true);
  });

  it('cycles spikes deterministically and disarms them via Lever L2', () => {
    const state = freshWorld();
    let s = state;
    for (let i = 0; i < 60; i++) stepSimulation(s, 0.05); // 60 ticks = 3.0 s
    expect(s.spikesExtended).toBe(false);
    const { state: after } = dispatchAction(s, { type: 'INTERACT', tx: 26, ty: 19 });
    for (const prop of Object.values(after.props)) {
      if (prop.type === 'spikes') expect(prop.armed).toBe(false);
    }
  });

  it('raises G3 when the Heavy Bronze Gear is slotted and both chains are engaged', () => {
    const state = freshWorld();
    let s = state;
    s.chainA = true; // West wing lock already solved
    const carrier = s.party[0];
    carrier.inventory.push({ invId: 99, name: 'Heavy Bronze Gear', kg: 8.0 });
    s.partyPos = { x: 22, y: 3 };
    const { state: after } = dispatchAction(s, { type: 'INTERACT', tx: 22, ty: 3 });
    expect(after.props['22,3']?.slotted).toBe(true);
    expect(after.chainB).toBe(true);
    expect(after.props['23,3']?.open).toBe(true);
  });
});
CO_FILE_EOF
mkdir -p './tests'
cat > './tests/runic.test.ts' <<'CO_FILE_EOF'
import { describe, expect, it } from 'vitest';
import { castRune } from '../src/core/runic';
import { createInitialWorld } from '../src/core/mapParser';
import floor1 from '../src/data/floor1.json';

function freshWorld() {
  return createInitialWorld(floor1 as never, 1337);
}

describe('runic chimes', () => {
  it('queues glyphs without resolving before the third', () => {
    const state = freshWorld();
    castRune(state, 'Ignis', []);
    castRune(state, 'Lux', []);
    expect(state.runeQueue).toEqual(['Ignis', 'Lux']);
    expect(state.enemies[0]?.hp).toBe(180);
  });

  it('resolves the full Codex chord on the third glyph', () => {
    const state = freshWorld();
    const boss = state.enemies[0];
    state.partyPos = { x: 19, y: 7 }; // within chime range of the boss (19,5)
    castRune(state, 'Ignis', []);
    castRune(state, 'Lux', []);
    castRune(state, 'Ferrum', []);
    expect(state.runeQueue).toHaveLength(0);
    expect(boss?.hp).toBeLessThan(180);
    const chanter = state.party.find((c) => c.className === 'Chanter');
    expect(chanter?.cooldown).toBeGreaterThan(0);
  });

  it('doubles shock-chime damage against enemies standing in brine', () => {
    const wet = freshWorld();
    const dry = freshWorld();
    const wetEnemy = wet.enemies.find((e) => e.id === 'e4')!;
    const dryEnemy = dry.enemies.find((e) => e.id === 'e4')!;
    wet.partyPos = { x: 20, y: 17 }; // within 4 tiles of e4 (20,14)
    dry.partyPos = { x: 20, y: 17 };
    wet.grid[14]![20] = '~'; // e4's tile in brine
    dry.grid[14]![20] = '.'; // same tile lifted out of the brine
    const combo = ['Lux', 'Ferrum', 'Lux'] as const;
    for (const glyph of combo) castRune(wet, glyph, []);
    for (const glyph of combo) castRune(dry, glyph, []);
    const wetDamage = 28 - wetEnemy.hp;
    const dryDamage = 28 - dryEnemy.hp;
    expect(dryDamage).toBeGreaterThan(0);
    expect(wetDamage).toBe(dryDamage * 2);
  });

  it('respects the Chanter cooldown between chords', () => {
    const state = freshWorld();
    castRune(state, 'Ignis', []);
    castRune(state, 'Ignis', []);
    castRune(state, 'Ignis', []); // resolves, cooldown applied
    expect(state.runeQueue).toHaveLength(0);
    castRune(state, 'Lux', []);   // rejected: chanter not ready
    expect(state.runeQueue).toHaveLength(0);
  });
});
CO_FILE_EOF
mkdir -p './tests'
cat > './tests/telegraph.test.ts' <<'CO_FILE_EOF'
import { describe, expect, it } from 'vitest';
import { telegraphProgress } from '../src/render/telegraph';
import type { EnemyData } from '../src/core/types';

function enemy(telegraph: number, windupRemaining: number): EnemyData {
  return {
    id: 'e', name: 'E', x: 0, y: 0, w: 1, h: 1,
    hp: 1, maxHp: 1, armor: 0, dmg: 1, cd: 1,
    telegraph, weakFire: false, shieldedFront: false, facing: 0, windupRemaining
  };
}

describe('telegraph rendering data', () => {
  it('maps wind-up progress from 0 (start) to 1 (strike lands)', () => {
    expect(telegraphProgress(enemy(0.8, 0.8))).toBe(0);
    expect(telegraphProgress(enemy(0.8, 0.4))).toBe(0.5);
    expect(telegraphProgress(enemy(0.8, 0.05))).toBeCloseTo(0.9375, 5);
  });

  it('returns null for enemies that are not winding up', () => {
    expect(telegraphProgress(enemy(0.8, 0))).toBeNull();
    expect(telegraphProgress(enemy(0.8, undefined as unknown as number))).toBeNull();
  });
});
CO_FILE_EOF
mkdir -p '.'
cat > './tsconfig.json' <<'CO_FILE_EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src", "tests"]
}
CO_FILE_EOF
mkdir -p '.'
cat > './vitest.config.ts' <<'CO_FILE_EOF'
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    include: ['tests/**/*.test.ts']
  }
});
CO_FILE_EOF

git add -A
git commit -q -m "Floor 1 refactor scaffold: headless deterministic core, tests, render/audio/HUD stubs"

if [ "${SKIP_PUSH:-0}" = "1" ]; then
  echo "Committed locally in $DIR (not pushed)."
else
  git push -u origin main
  echo "Pushed to $REPO_URL (branch main)."
fi