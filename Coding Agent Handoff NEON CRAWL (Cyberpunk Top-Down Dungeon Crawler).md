# Coding Agent Handoff: NEON CRAWL (Cyberpunk Top-Down Dungeon Crawler)

## 1. Project Overview & Goal
Build **NEON CRAWL**, a top-down pixel-art cyberpunk dungeon crawler demo built with **Phaser 3**, **Vite**, and **TypeScript**, using free cyberpunk assets from **itch.io** and zero external audio files (all SFX and dark-synth BGM are synthesized via the browser's **WebAudio API**). The build outputs a static bundle in `./dist` ready to host on **Surge.sh**.

The layout and tactile UX are modeled after a classic retro dungeon-crawler UI—featuring a framed main viewport with click-to-move/path preview, a top HUD bar (`BIO` / `RAM`), a top-right `Mini-Map` camera, a bottom-right `4x4 Inventory` grid, and a bottom action bar (`HACK`, `MOD`, `JACK OUT`, `SFX`, `BGM`)—re-skinned for a neon-noir / netrunner setting[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span).

---

## 2. Tech Stack & Dependencies
* **Runtime / Bundler:** Node.js, Vite (`vanilla-ts`), TypeScript
* **Game Framework:** `phaser` (v3.x) with `pixelArt: true` and `roundPixels: true`
* **Pathfinding:** `easystarjs` (grid-based A* pathfinding for player movement and drone AI)
* **Deployment:** `surge` (devDependency) deploying `./dist` to a `.surge.sh` subdomain

### Setup Commands
```bash
npm create vite@latest neon-crawl -- --template vanilla-ts
cd neon-crawl
npm install phaser easystarjs
npm install --save-dev surge
mkdir -p public/assets/{tiles,sprites,ui,maps} src/{scenes,systems,entities}
```

### `vite.config.ts`
Ensure relative asset paths so Surge.sh subdomains resolve assets reliably:
```ts
import { defineConfig } from 'vite';

export default defineConfig({
  base: './',
});
```

### `package.json` Scripts
```json
"scripts": {
  "dev": "vite",
  "build": "tsc && vite build",
  "deploy": "npm run build && surge ./dist neon-crawl-demo.surge.sh"
}
```

---

## 3. Free Itch.io Assets & Visual Conventions
For the demo, source free 16x16 pixel-art packs on itch.io (CC0 / free demo friendly):
* **Tileset (`public/assets/tiles/cyber_tileset.png`):** e.g., *Cyberpunk Top Down Tileset* by Analog Studios or *Sci-Fi Lab / Cyberpunk Tileset (16x16)* by ansimuz (dark metallic grid floors, neon-trimmed walls, server/terminal tiles).
* **Characters & Enemies (`public/assets/sprites/runner.png`, `sec_bot.png`):** e.g., *Cyberpunk Character Pack* by oco or *Sci-Fi Top-Down Characters* by CraftPix (Netrunner protagonist and security drones/bots). Note that the current starter code uses colored rectangles/graphics placeholders in several spots (`runner` sprite key is referenced in `DungeonScene.ts`—ensure `BootScene.ts` loads `runner` or swaps to placeholder graphics until spritesheets are wired).
* **UI / Icons (`public/assets/ui/cyber_icons.png`):** e.g., *1-Bit / Cyberpunk UI Pack* by Kenney + monospace / pixel bitmap styling (`Press Start 2P`, `VT323`, or `monospace`).

---

## 4. Target Repository Structure
```text
neon-crawl/
├── index.html
├── package.json
├── vite.config.ts
├── public/
│   └── assets/
│       ├── tiles/cyber_tileset.png
│       ├── sprites/runner.png
│       ├── sprites/sec_bot.png
│       └── ui/cyber_icons.png
└── src/
    ├── main.ts                  # Phaser config (960x720, pixelArt: true, scenes)
    ├── scenes/
    │   ├── BootScene.ts         # Asset preloader -> starts DungeonScene
    │   ├── DungeonScene.ts      # BSP sector loop, A* pathing, combat, hacks, cameras
    │   └── UIScene.ts           # HUD frame, BIO/RAM, Mini-Map border, 4x4 Inventory, buttons
    └── systems/
        ├── DungeonGenerator.ts  # Recursive BSP generator + progression placement
        ├── DroneAI.ts           # Turn-linked grid pathfinding & attack logic for drones
        ├── IceBreakerModal.ts   # 3-node hex sequence hacking minigame modal
        └── CyberAudio.ts        # WebAudio SFX + 112 BPM D-Phrygian bassline + hack ducking
```

---

## 5. Core Systems & Gameplay Mechanics

### A. Procedural BSP Dungeon & Progression (`src/systems/DungeonGenerator.ts`)
* **Tile Types (`TileType`):** `VOID (0)`, `WALL (1)`, `FLOOR (2)`, `CORRIDOR (3)`, `BLAST_DOOR_LOCKED (4)`, `BLAST_DOOR_OPEN (5)`, `TERMINAL (6)`.
* **BSP Splitting:** Recursively splits space into `BSPNode` partitions down to `minLeafSize`, carves rectangular rooms inside leaves, and connects sibling partitions with orthogonal L-shaped corridors.
* **Soft-Lock-Free Progression:**
  1. Sorts rooms by Manhattan distance from Room 0 (`PLAYER` spawn).
  2. Places `KEYCARD` (`keyId: 'SEC_KEY_ALPHA'`) in a mid-tier room (`sorted[Math.floor(sorted.length / 2)]`).
  3. Designates the furthest room as the vault, places a `TERMINAL` at its center, and seals adjacent `CORRIDOR` entry tiles with `BLAST_DOOR_LOCKED`.
  4. Spawns `ENEMY_DRONE` entities in intermediate rooms.

### B. Tactical Movement, Cameras & Doors (`src/scenes/DungeonScene.ts`)
* **Canvas & Viewports (`960x720`):**
  * `UIScene` launches in parallel on top of `DungeonScene` and draws the framing (`Main Dungeon Frame` at `16, 44, 636, 616`; `Mini-Map Frame` at `677, 74, 246, 246`; `Inventory Frame` at `677, 420, 246, 246`).
  * Main camera viewport is `(24, 52, 620, 600)` at `3x` zoom following `player` with `roundPixels: true`.
  * Secondary Mini-Map camera is at `(685, 82, 230, 230)` zoomed out (`~0.32x–0.45x`) following `player`.
* **Click-to-Move / Interact:** Clicks with `pointer.x > 644` are ignored by the dungeon click handler so UI interactions don't trigger movement.
* **Locked Blast Doors:** Clicking an adjacent `BLAST_DOOR_LOCKED` tile unlocks it to `BLAST_DOOR_OPEN` and refreshes `EasyStar` acceptable tiles if the player holds `SEC_KEY_ALPHA`; otherwise emits `'ACCESS DENIED: REQUIRES ALPHA KEYCARD'` and plays denial SFX.
* **Keycards & Sector Progression:** Stepping onto a keycard collects `SEC_KEY_ALPHA` and emits `'item-acquired'`. Stepping onto or hacking a `TERMINAL` advances `sectorLevel` and generates a new sector.

### C. Drone AI & ICE-Breaker Hacking (`src/systems/DroneAI.ts`, `src/systems/IceBreakerModal.ts`)
* **Turn-Linked Drone AI:** After player actions/turns, active drones (`hp > 0`) check Manhattan distance to the player:
  * Distance `=== 1`: attacks player (`damage`, also drains a small amount of `RAM`).
  * Distance `<= 8`: uses `EasyStar` to step toward the player without overlapping the player or another drone.
* **Plasma Katana / EMP Strike:** Clicking an adjacent drone deals `20` damage (spending `10 RAM` for overload) or `12` damage if `RAM < 10`, updates the drone's health bar, and advances the turn.
* **ICE-Breaker Minigame:** Interacting with a `TERMINAL` opens a 3-code hex sequence challenge (`sequence.length = 3`, `attemptsLeft = 3`) from `['1C', '7A', 'F2', 'C9', '4E', 'B8', '9D', '3F']`.
  * Success: restores `+25 RAM` (capped at 100) and advances to the next sector.
  * Failure (0 attempts left): applies `-15 BIO` shock damage and emits `'ICE SHOCK! -15 BIO'`.

### D. Procedural WebAudio Synthesizer & Bassline Ducking (`src/systems/CyberAudio.ts`)
* **Zero External Audio Files:** Uses `AudioContext` (lazily initialized and resumed on user gesture, with `webkitAudioContext` fallback).
* **SFX Methods:** `playStep()`, `playKeycardPickup()`, `playBlastDoorOpen()`, `playAccessDenied()`, `playPlasmaSlash(overloaded)`, `playHexNode(valid)`, `playHackSuccess()`, `playDamageShock()`.
* **112 BPM Dark-Synth Bassline:** Lookahead sequencer (`25ms` interval scheduling `100ms` ahead) playing a 16-step MIDI bass pattern (`[38, 38, 50, 38, 41, 38, 44, 43, 38, 38, 50, 38, 41, 43, 36, 48]`) through a lowpass filter (`Q: 3.2`) and `musicGain` bus using dual oscillators (`sawtooth` + `triangle`).
* **Hack Ducking (`setHackDucking(active)`):** When `IceBreakerModal.open()` runs, sets `setHackDucking(true)` to smoothly duck music gain (`0.14` -> `0.035`) and lower lowpass cutoff (`1100 Hz` -> `320 Hz`), restoring normal levels in `IceBreakerModal.close()`.
* **Controls:** `toggleSfx()` and `toggleBgm()` are exposed for the bottom bar toggles in `UIScene`.

---

## 6. Reference Implementation Code

### `src/main.ts`
```ts
import Phaser from 'phaser';
import { BootScene } from './scenes/BootScene';
import { DungeonScene } from './scenes/DungeonScene';
import { UIScene } from './scenes/UIScene';

const config: Phaser.Types.Core.GameConfig = {
  type: Phaser.AUTO,
  parent: 'app',
  width: 960,
  height: 720,
  backgroundColor: '#0d0b14',
  pixelArt: true,
  roundPixels: true,
  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH,
  },
  scene: [BootScene, DungeonScene, UIScene],
};

new Phaser.Game(config);
```

### `src/scenes/BootScene.ts` (Minimal Loader to Complete the Scene List)
```ts
import Phaser from 'phaser';

export class BootScene extends Phaser.Scene {
  constructor() {
    super('BootScene');
  }

  preload() {
    // Load free itch.io spritesheets/tilesets here when ready, e.g.:
    // this.load.spritesheet('runner', 'assets/sprites/runner.png', { frameWidth: 16, frameHeight: 16 });
  }

  create() {
    this.scene.start('DungeonScene');
  }
}
```

### `src/systems/DungeonGenerator.ts`
```ts
export enum TileType {
  VOID = 0,
  WALL = 1,
  FLOOR = 2,
  CORRIDOR = 3,
  BLAST_DOOR_LOCKED = 4,
  BLAST_DOOR_OPEN = 5,
  TERMINAL = 6,
}

export interface Room {
  id: number;
  x: number;
  y: number;
  w: number;
  h: number;
  center: { x: number; y: number };
}

export interface DungeonEntitySpawn {
  type: 'PLAYER' | 'KEYCARD' | 'TERMINAL' | 'ENEMY_DRONE';
  x: number;
  y: number;
  keyId?: string;
}

export interface GeneratedSector {
  width: number;
  height: number;
  grid: TileType[][];
  rooms: Room[];
  spawns: DungeonEntitySpawn[];
}

class BSPNode {
  left?: BSPNode;
  right?: BSPNode;
  room?: Room;

  constructor(
    public x: number,
    public y: number,
    public w: number,
    public h: number
  ) {}

  split(minSize: number): boolean {
    if (this.left || this.right) return false;

    let splitH = Math.random() > 0.5;
    if (this.w > this.h && this.w / this.h >= 1.25) splitH = false;
    else if (this.h > this.w && this.h / this.w >= 1.25) splitH = true;

    const max = (splitH ? this.h : this.w) - minSize;
    if (max <= minSize) return false;

    const splitAt = Math.floor(Math.random() * (max - minSize + 1)) + minSize;

    if (splitH) {
      this.left = new BSPNode(this.x, this.y, this.w, splitAt);
      this.right = new BSPNode(this.x, this.y + splitAt, this.w, this.h - splitAt);
    } else {
      this.left = new BSPNode(this.x, this.y, splitAt, this.h);
      this.right = new BSPNode(this.x + splitAt, this.y, this.w - splitAt, this.h);
    }
    return true;
  }
}

export class DungeonGenerator {
  private roomCounter = 0;

  public generate(width = 48, height = 48, minLeafSize = 10): GeneratedSector {
    this.roomCounter = 0;
    const grid: TileType[][] = Array.from({ length: height }, () =>
      Array(width).fill(TileType.WALL)
    );

    const root = new BSPNode(1, 1, width - 2, height - 2);
    const nodes: BSPNode[] = [root];

    let didSplit = true;
    while (didSplit) {
      didSplit = false;
      for (const node of [...nodes]) {
        if (!node.left && !node.right) {
          if (node.w > minLeafSize * 2 || node.h > minLeafSize * 2) {
            if (node.split(minLeafSize)) {
              nodes.push(node.left!, node.right!);
              didSplit = true;
            }
          }
        }
      }
    }

    const rooms: Room[] = [];
    this.carveRooms(root, grid, rooms);
    this.connectNodes(root, grid);
    const spawns = this.populateProgression(grid, rooms);

    return { width, height, grid, rooms, spawns };
  }

  private carveRooms(node: BSPNode, grid: TileType[][], rooms: Room[]) {
    if (node.left || node.right) {
      if (node.left) this.carveRooms(node.left, grid, rooms);
      if (node.right) this.carveRooms(node.right, grid, rooms);
      return;
    }

    const roomW = Math.floor(Math.random() * (node.w - 5)) + 4;
    const roomH = Math.floor(Math.random() * (node.h - 5)) + 4;
    const roomX = node.x + Math.floor(Math.random() * (node.w - roomW - 1)) + 1;
    const roomY = node.y + Math.floor(Math.random() * (node.h - roomH - 1)) + 1;

    const room: Room = {
      id: this.roomCounter++,
      x: roomX,
      y: roomY,
      w: roomW,
      h: roomH,
      center: {
        x: Math.floor(roomX + roomW / 2),
        y: Math.floor(roomY + roomH / 2),
      },
    };

    node.room = room;
    rooms.push(room);

    for (let y = roomY; y < roomY + roomH; y++) {
      for (let x = roomX; x < roomX + roomW; x++) {
        grid[y][x] = TileType.FLOOR;
      }
    }
  }

  private getRoom(node: BSPNode): Room | undefined {
    if (node.room) return node.room;
    const leftRoom = node.left ? this.getRoom(node.left) : undefined;
    const rightRoom = node.right ? this.getRoom(node.right) : undefined;
    if (!leftRoom) return rightRoom;
    if (!rightRoom) return leftRoom;
    return Math.random() > 0.5 ? leftRoom : rightRoom;
  }

  private connectNodes(node: BSPNode, grid: TileType[][]) {
    if (!node.left || !node.right) return;
    this.connectNodes(node.left, grid);
    this.connectNodes(node.right, grid);

    const r1 = this.getRoom(node.left);
    const r2 = this.getRoom(node.right);
    if (!r1 || !r2) return;

    let { x, y } = r1.center;
    const target = r2.center;

    while (x !== target.x) {
      if (grid[y][x] === TileType.WALL) grid[y][x] = TileType.CORRIDOR;
      x += x < target.x ? 1 : -1;
    }
    while (y !== target.y) {
      if (grid[y][x] === TileType.WALL) grid[y][x] = TileType.CORRIDOR;
      y += y < target.y ? 1 : -1;
    }
  }

  private populateProgression(grid: TileType[][], rooms: Room[]): DungeonEntitySpawn[] {
    const spawns: DungeonEntitySpawn[] = [];
    if (rooms.length < 3) return spawns;

    const startRoom = rooms[0];
    const sorted = [...rooms].sort((a, b) => {
      const distA = Math.abs(a.center.x - startRoom.center.x) + Math.abs(a.center.y - startRoom.center.y);
      const distB = Math.abs(b.center.x - startRoom.center.x) + Math.abs(b.center.y - startRoom.center.y);
      return distA - distB;
    });

    spawns.push({ type: 'PLAYER', x: startRoom.center.x, y: startRoom.center.y });

    const keyRoom = sorted[Math.floor(sorted.length / 2)];
    spawns.push({
      type: 'KEYCARD',
      x: keyRoom.center.x,
      y: keyRoom.center.y,
      keyId: 'SEC_KEY_ALPHA',
    });

    const vaultRoom = sorted[sorted.length - 1];
    grid[vaultRoom.center.y][vaultRoom.center.x] = TileType.TERMINAL;
    spawns.push({ type: 'TERMINAL', x: vaultRoom.center.x, y: vaultRoom.center.y });

    this.sealRoomEntrances(grid, vaultRoom);

    for (let i = 1; i < sorted.length - 1; i++) {
      const r = sorted[i];
      if (r.id === keyRoom.id) continue;
      spawns.push({ type: 'ENEMY_DRONE', x: r.center.x, y: r.center.y });
    }

    return spawns;
  }

  private sealRoomEntrances(grid: TileType[][], room: Room) {
    for (let x = room.x; x < room.x + room.w; x++) {
      if (grid[room.y - 1]?.[x] === TileType.CORRIDOR) {
        grid[room.y - 1][x] = TileType.BLAST_DOOR_LOCKED;
      }
      if (grid[room.y + room.h]?.[x] === TileType.CORRIDOR) {
        grid[room.y + room.h][x] = TileType.BLAST_DOOR_LOCKED;
      }
    }
    for (let y = room.y; y < room.y + room.h; y++) {
      if (grid[y]?.[room.x - 1] === TileType.CORRIDOR) {
        grid[y][room.x - 1] = TileType.BLAST_DOOR_LOCKED;
      }
      if (grid[y]?.[room.x + room.w] === TileType.CORRIDOR) {
        grid[y][room.x + room.w] = TileType.BLAST_DOOR_LOCKED;
      }
    }
  }
}
```

### `src/systems/DroneAI.ts`
```ts
import EasyStar from 'easystarjs';
import { TileType } from './DungeonGenerator';

export interface DroneEntity {
  id: string;
  gx: number;
  gy: number;
  hp: number;
  maxHp: number;
  damage: number;
  sprite: Phaser.GameObjects.Rectangle;
  hpBar: Phaser.GameObjects.Graphics;
}

export class DroneAI {
  private pathfinder = new EasyStar.js();

  constructor(grid: TileType[][]) {
    this.setGrid(grid);
  }

  public setGrid(grid: TileType[][]) {
    this.pathfinder.setGrid(grid);
    this.pathfinder.setAcceptableTiles([
      TileType.FLOOR,
      TileType.CORRIDOR,
      TileType.BLAST_DOOR_OPEN,
    ]);
  }

  public stepDrones(
    drones: DroneEntity[],
    playerGx: number,
    playerGy: number,
    onAttackPlayer: (dmg: number, drone: DroneEntity) => void,
    onDroneMoved: (drone: DroneEntity) => void
  ) {
    drones.forEach((drone) => {
      if (drone.hp <= 0) return;

      const dist = Math.abs(drone.gx - playerGx) + Math.abs(drone.gy - playerGy);

      if (dist === 1) {
        onAttackPlayer(drone.damage, drone);
        return;
      }

      if (dist <= 8) {
        this.pathfinder.findPath(drone.gx, drone.gy, playerGx, playerGy, (path) => {
          if (!path || path.length < 2) return;
          const next = path[1];
          if (next.x === playerGx && next.y === playerGy) return;
          const occupied = drones.some((d) => d.hp > 0 && d.gx === next.x && d.gy === next.y);
          if (occupied) return;

          drone.gx = next.x;
          drone.gy = next.y;
          onDroneMoved(drone);
        });
        this.pathfinder.calculate();
      }
    });
  }
}
```

### `src/systems/IceBreakerModal.ts`
```ts
import Phaser from 'phaser';
import { CyberAudio } from './CyberAudio';

export interface HackResult {
  success: boolean;
  targetType: 'TERMINAL' | 'DRONE';
}

export class IceBreakerModal {
  private container!: Phaser.GameObjects.Container;
  private sequence: string[] = [];
  private currentIndex = 0;
  private attemptsLeft = 3;
  private targetType: 'TERMINAL' | 'DRONE' = 'TERMINAL';
  private onComplete?: (result: HackResult) => void;

  private readonly hexPool = ['1C', '7A', 'F2', 'C9', '4E', 'B8', '9D', '3F'];
  private statusText!: Phaser.GameObjects.Text;
  private seqText!: Phaser.GameObjects.Text;

  constructor(private scene: Phaser.Scene) {}

  public open(targetType: 'TERMINAL' | 'DRONE', onComplete: (result: HackResult) => void) {
    this.close();
    CyberAudio.setHackDucking(true);

    this.targetType = targetType;
    this.onComplete = onComplete;
    this.attemptsLeft = 3;
    this.currentIndex = 0;
    this.sequence = Array.from({ length: 3 }, () =>
      this.hexPool[Math.floor(Math.random() * this.hexPool.length)]
    );

    const panel = this.scene.add.rectangle(334, 352, 440, 290, 0x120f1d, 0.97)
      .setStrokeStyle(3, 0x00f0ff);

    const title = this.scene.add.text(334, 232, `ICE BREAKER // ${targetType}`, {
      fontFamily: 'monospace',
      fontSize: '20px',
      color: '#00f0ff',
    }).setOrigin(0.5);

    this.seqText = this.scene.add.text(334, 272, this.formatSequence(), {
      fontFamily: 'monospace',
      fontSize: '22px',
      color: '#facc15',
    }).setOrigin(0.5);

    this.statusText = this.scene.add.text(334, 306, `ATTEMPTS REMAINING: ${this.attemptsLeft}`, {
      fontFamily: 'monospace',
      fontSize: '14px',
      color: '#cbd5e1',
    }).setOrigin(0.5);

    const buttons: Phaser.GameObjects.GameObject[] = [panel, title, this.seqText, this.statusText];

    this.hexPool.forEach((code, idx) => {
      const col = idx % 4;
      const row = Math.floor(idx / 4);
      const bx = 214 + col * 80;
      const by = 362 + row * 56;

      const box = this.scene.add.rectangle(bx, by, 66, 40, 0x241d38)
        .setStrokeStyle(2, 0x7c7484)
        .setInteractive({ useHandCursor: true });

      const label = this.scene.add.text(bx, by, code, {
        fontFamily: 'monospace',
        fontSize: '18px',
        color: '#ffffff',
      }).setOrigin(0.5);

      box.on('pointerdown', () => this.handleCodePick(code, box));
      buttons.push(box, label);
    });

    this.container = this.scene.add.container(0, 0, buttons).setDepth(100);
  }

  private formatSequence(): string {
    return this.sequence
      .map((code, i) => (i < this.currentIndex ? `[✓ ${code}]` : i === this.currentIndex ? `> ${code} <` : code))
      .join('  ');
  }

  private handleCodePick(code: string, box: Phaser.GameObjects.Rectangle) {
    if (code === this.sequence[this.currentIndex]) {
      CyberAudio.playHexNode(true);
      this.currentIndex++;
      box.setFillStyle(0x065f46);
      this.seqText.setText(this.formatSequence());

      if (this.currentIndex >= this.sequence.length) {
        const cb = this.onComplete;
        const type = this.targetType;
        this.close();
        cb?.({ success: true, targetType: type });
      }
    } else {
      CyberAudio.playHexNode(false);
      this.attemptsLeft--;
      box.setFillStyle(0x7f1d1d);
      this.statusText.setText(`ICE TRACE! ATTEMPTS LEFT: ${this.attemptsLeft}`);

      if (this.attemptsLeft <= 0) {
        const cb = this.onComplete;
        const type = this.targetType;
        this.close();
        cb?.({ success: false, targetType: type });
      }
    }
  }

  public close() {
    CyberAudio.setHackDucking(false);
    if (this.container) {
      this.container.destroy(true);
    }
  }
}
```

### `src/systems/CyberAudio.ts`
```ts
export class CyberAudio {
  private static ctx: AudioContext | null = null;
  private static sfxMuted = false;
  private static bgmMuted = false;

  private static musicGain: GainNode | null = null;
  private static musicFilter: BiquadFilterNode | null = null;
  private static sequencerTimer: number | null = null;
  private static isDucked = false;
  private static stepIndex = 0;
  private static nextNoteTime = 0;

  private static readonly BASS_PATTERN: (number | null)[] = [
    38, 38, 50, 38,
    41, 38, 44, 43,
    38, 38, 50, 38,
    41, 43, 36, 48,
  ];
  private static readonly TEMPO_BPM = 112;

  private static getContext(): AudioContext | null {
    if (!this.ctx && typeof window !== 'undefined') {
      const AudioCtx =
        window.AudioContext ||
        (window as unknown as { webkitAudioContext: typeof AudioContext }).webkitAudioContext;
      if (AudioCtx) {
        this.ctx = new AudioCtx();
        this.initMusicBus(this.ctx);
      }
    }
    if (this.ctx && this.ctx.state === 'suspended') {
      this.ctx.resume().catch(() => {});
    }
    if (this.ctx && this.sequencerTimer === null) {
      this.startBasslineLoop();
    }
    return this.ctx;
  }

  private static initMusicBus(ctx: AudioContext) {
    this.musicFilter = ctx.createBiquadFilter();
    this.musicFilter.type = 'lowpass';
    this.musicFilter.frequency.setValueAtTime(1100, ctx.currentTime);
    this.musicFilter.Q.setValueAtTime(3.2, ctx.currentTime);

    this.musicGain = ctx.createGain();
    this.musicGain.gain.setValueAtTime(this.bgmMuted ? 0 : 0.14, ctx.currentTime);

    this.musicFilter.connect(this.musicGain);
    this.musicGain.connect(ctx.destination);
  }

  public static startBasslineLoop() {
    const ctx = this.getContext();
    if (!ctx || this.sequencerTimer !== null) return;

    this.stepIndex = 0;
    this.nextNoteTime = ctx.currentTime + 0.05;

    this.sequencerTimer = window.setInterval(() => {
      if (!this.ctx || this.ctx.state !== 'running') return;
      const secondsPer16th = 60.0 / this.TEMPO_BPM / 4;

      while (this.nextNoteTime < this.ctx.currentTime + 0.1) {
        const midi = this.BASS_PATTERN[this.stepIndex % this.BASS_PATTERN.length];
        if (midi !== null && !this.bgmMuted) {
          this.scheduleBassStep(this.ctx, midi, this.nextNoteTime, secondsPer16th * 0.85, this.stepIndex);
        }
        this.nextNoteTime += secondsPer16th;
        this.stepIndex++;
      }
    }, 25);
  }

  private static scheduleBassStep(
    ctx: AudioContext,
    midiNote: number,
    time: number,
    duration: number,
    step: number
  ) {
    if (!this.musicFilter) return;

    const freq = 440 * Math.pow(2, (midiNote - 69) / 12);
    const saw = ctx.createOscillator();
    const sub = ctx.createOscillator();
    const stepGain = ctx.createGain();

    saw.type = 'sawtooth';
    saw.frequency.setValueAtTime(freq, time);
    saw.detune.setValueAtTime(step % 4 === 2 ? 9 : -6, time);

    sub.type = 'triangle';
    sub.frequency.setValueAtTime(freq, time);

    const accent = step % 4 === 0 ? 1.0 : 0.72;
    stepGain.gain.setValueAtTime(0.001, time);
    stepGain.gain.linearRampToValueAtTime(0.55 * accent, time + 0.012);
    stepGain.gain.exponentialRampToValueAtTime(0.001, time + duration);

    saw.connect(stepGain);
    sub.connect(stepGain);
    stepGain.connect(this.musicFilter);

    saw.start(time);
    sub.start(time);
    saw.stop(time + duration + 0.01);
    sub.stop(time + duration + 0.01);
  }

  public static setHackDucking(active: boolean) {
    this.isDucked = active;
    const ctx = this.getContext();
    if (!ctx || !this.musicGain || !this.musicFilter) return;

    const now = ctx.currentTime;
    const targetGain = this.bgmMuted ? 0 : active ? 0.035 : 0.14;
    const targetFreq = active ? 320 : 1100;

    this.musicGain.gain.cancelScheduledValues(now);
    this.musicGain.gain.setTargetAtTime(targetGain, now, 0.08);

    this.musicFilter.frequency.cancelScheduledValues(now);
    this.musicFilter.frequency.setTargetAtTime(targetFreq, now, 0.08);
  }

  public static toggleBgm(): boolean {
    this.bgmMuted = !this.bgmMuted;
    const ctx = this.getContext();
    if (ctx && this.musicGain) {
      const targetGain = this.bgmMuted ? 0 : this.isDucked ? 0.035 : 0.14;
      this.musicGain.gain.setTargetAtTime(targetGain, ctx.currentTime, 0.05);
    }
    return this.bgmMuted;
  }

  public static toggleSfx(): boolean {
    this.sfxMuted = !this.sfxMuted;
    return this.sfxMuted;
  }

  public static playStep() {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();

    osc.type = 'triangle';
    osc.frequency.setValueAtTime(140, now);
    osc.frequency.exponentialRampToValueAtTime(55, now + 0.06);

    gain.gain.setValueAtTime(0.08, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);

    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(now);
    osc.stop(now + 0.06);
  }

  public static playKeycardPickup() {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    const notes = [587.33, 880, 1174.66];
    notes.forEach((freq, i) => {
      const now = ctx.currentTime + i * 0.065;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();

      osc.type = 'square';
      osc.frequency.setValueAtTime(freq, now);

      gain.gain.setValueAtTime(0.09, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.14);

      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(now);
      osc.stop(now + 0.14);
    });
  }

  public static playBlastDoorOpen() {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const oscGain = ctx.createGain();
    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(75, now);
    osc.frequency.linearRampToValueAtTime(190, now + 0.28);

    oscGain.gain.setValueAtTime(0.11, now);
    oscGain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);

    osc.connect(oscGain);
    oscGain.connect(ctx.destination);
    osc.start(now);
    osc.stop(now + 0.3);

    this.playNoiseBurst(0.24, 1800, 'bandpass', 0.1);
  }

  public static playAccessDenied() {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    [0, 0.11].forEach((offset) => {
      const now = ctx.currentTime + offset;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();

      osc.type = 'sawtooth';
      osc.frequency.setValueAtTime(110, now);
      osc.frequency.linearRampToValueAtTime(85, now + 0.08);

      gain.gain.setValueAtTime(0.12, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);

      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(now);
      osc.stop(now + 0.09);
    });
  }

  public static playPlasmaSlash(overloaded = false) {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();

    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(overloaded ? 920 : 620, now);
    osc.frequency.exponentialRampToValueAtTime(95, now + 0.18);

    gain.gain.setValueAtTime(0.14, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.19);

    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(now);
    osc.stop(now + 0.19);

    this.playNoiseBurst(0.14, 2400, 'highpass', 0.12);
  }

  public static playHexNode(valid: boolean) {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();

    osc.type = valid ? 'sine' : 'square';
    osc.frequency.setValueAtTime(valid ? 740 : 150, now);
    osc.frequency.exponentialRampToValueAtTime(valid ? 1040 : 70, now + 0.09);

    gain.gain.setValueAtTime(0.1, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.095);

    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(now);
    osc.stop(now + 0.095);
  }

  public static playHackSuccess() {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    const arp = [330, 440, 659.25, 880, 1318.5];
    arp.forEach((freq, idx) => {
      const now = ctx.currentTime + idx * 0.055;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();

      osc.type = 'triangle';
      osc.frequency.setValueAtTime(freq, now);

      gain.gain.setValueAtTime(0.11, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);

      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(now);
      osc.stop(now + 0.18);
    });
  }

  public static playDamageShock() {
    if (this.sfxMuted) return;
    const ctx = this.getContext();
    if (!ctx) return;

    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();

    osc.type = 'square';
    osc.frequency.setValueAtTime(190, now);
    osc.frequency.linearRampToValueAtTime(48, now + 0.22);

    gain.gain.setValueAtTime(0.15, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.23);

    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(now);
    osc.stop(now + 0.23);

    this.playNoiseBurst(0.2, 900, 'bandpass', 0.15);
  }

  private static playNoiseBurst(
    duration: number,
    filterFreq: number,
    filterType: BiquadFilterType,
    volume: number
  ) {
    const ctx = this.getContext();
    if (!ctx) return;

    const bufferSize = Math.floor(ctx.sampleRate * duration);
    const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
    const data = buffer.getChannelData(0);
    for (let i = 0; i < bufferSize; i++) {
      data[i] = Math.random() * 2 - 1;
    }

    const noise = ctx.createBufferSource();
    noise.buffer = buffer;

    const filter = ctx.createBiquadFilter();
    filter.type = filterType;
    filter.frequency.value = filterFreq;

    const gain = ctx.createGain();
    const now = ctx.currentTime;
    gain.gain.setValueAtTime(volume, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

    noise.connect(filter);
    filter.connect(gain);
    gain.connect(ctx.destination);

    noise.start(now);
    noise.stop(now + duration);
  }
}
```

### `src/scenes/DungeonScene.ts` (Complete Integration)
```ts
import Phaser from 'phaser';
import EasyStar from 'easystarjs';
import { DungeonGenerator, GeneratedSector, TileType } from '../systems/DungeonGenerator';
import { DroneAI, DroneEntity } from '../systems/DroneAI';
import { IceBreakerModal } from '../systems/IceBreakerModal';
import { CyberAudio } from '../systems/CyberAudio';

export class DungeonScene extends Phaser.Scene {
  private sector!: GeneratedSector;
  private sectorLevel = 1;
  private player!: Phaser.GameObjects.Sprite | Phaser.GameObjects.Rectangle;
  private keycards = new Set<string>();
  private keycardSprites = new Map<string, Phaser.GameObjects.Rectangle>();
  private mapGraphics!: Phaser.GameObjects.Graphics;
  private pathGraphics!: Phaser.GameObjects.Graphics;
  private pathfinder = new EasyStar.js();
  private tileSize = 16;

  private bio = 95;
  private ram = 100;
  private drones: DroneEntity[] = [];
  private droneAI!: DroneAI;
  private iceModal!: IceBreakerModal;
  private isHacking = false;

  constructor() {
    super('DungeonScene');
  }

  create() {
    this.scene.launch('UIScene');
    this.mapGraphics = this.add.graphics();
    this.pathGraphics = this.add.graphics().setDepth(5);
    this.iceModal = new IceBreakerModal(this);

    this.loadNewSector();

    this.cameras.main.setViewport(24, 52, 620, 600);
    this.cameras.main.setZoom(3);
    this.cameras.main.startFollow(this.player, true, 0.15, 0.15);

    this.cameras.add(685, 82, 230, 230)
      .setZoom(0.32)
      .setBackgroundColor(0x09070f)
      .startFollow(this.player);

    this.input.on('pointerdown', (pointer: Phaser.Input.Pointer) => {
      if (pointer.x > 644 || this.isHacking) return;
      const worldPt = this.cameras.main.getWorldPoint(pointer.x, pointer.y);
      const tx = Math.floor(worldPt.x / this.tileSize);
      const ty = Math.floor(worldPt.y / this.tileSize);
      this.handleTileClick(tx, ty);
    });
  }

  private loadNewSector() {
    this.keycards.clear();
    this.keycardSprites.forEach((s) => s.destroy());
    this.keycardSprites.clear();

    this.drones.forEach((d) => {
      d.sprite.destroy();
      d.hpBar.destroy();
    });
    this.drones = [];

    const generator = new DungeonGenerator();
    this.sector = generator.generate(44, 44, 9);
    this.droneAI = new DroneAI(this.sector.grid);

    this.updatePathfinderGrid();
    this.drawSectorTiles();

    let droneIdx = 0;
    for (const spawn of this.sector.spawns) {
      const px = spawn.x * this.tileSize + 8;
      const py = spawn.y * this.tileSize + 8;

      if (spawn.type === 'PLAYER') {
        if (!this.player) {
          this.player = this.textures.exists('runner')
            ? this.add.sprite(px, py, 'runner').setDepth(10)
            : this.add.rectangle(px, py, 12, 12, 0x00f0ff).setDepth(10);
        } else {
          this.player.setPosition(px, py);
        }
      } else if (spawn.type === 'KEYCARD' && spawn.keyId) {
        const card = this.add.rectangle(px, py, 10, 7, 0xfacc15).setDepth(8);
        this.keycardSprites.set(`${spawn.x},${spawn.y}`, card);
      } else if (spawn.type === 'ENEMY_DRONE') {
        const sprite = this.add.rectangle(px, py, 12, 12, 0xff2a85).setDepth(9);
        const hpBar = this.add.graphics().setDepth(11);
        const drone: DroneEntity = {
          id: `DRONE_${droneIdx++}`, gx: spawn.x, gy: spawn.y, hp: 30, maxHp: 30, damage: 12, sprite, hpBar, }; this.drawDroneHp(drone); this.drones.push(drone); } }  this.events.emit('sector-changed', this.sectorLevel); this.emitVitals(); }  private updatePathfinderGrid() { this.pathfinder.setGrid(this.sector.grid); this.pathfinder.setAcceptableTiles([ TileType.FLOOR, TileType.CORRIDOR, TileType.BLAST_DOOR_OPEN, TileType.TERMINAL, ]); }  private drawSectorTiles() { this.mapGraphics.clear(); const colors: Record<TileType, number> = { [TileType.VOID]: 0x09070f, [TileType.WALL]: 0x241b35, [TileType.FLOOR]: 0x13111c, [TileType.CORRIDOR]: 0x191626, [TileType.BLAST_DOOR_LOCKED]: 0xff2a55, [TileType.BLAST_DOOR_OPEN]: 0x10b981, [TileType.TERMINAL]: 0x00f0ff, };  for (let y = 0; y < this.sector.height; y++) { for (let x = 0; x < this.sector.width; x++) { const tile = this.sector.grid[y][x]; this.mapGraphics.fillStyle(colors[tile], 1); this.mapGraphics.fillRect(x * 16, y * 16, 16, 16);  if (tile !== TileType.WALL) { this.mapGraphics.lineStyle(1, 0x252136, 0.45); this.mapGraphics.strokeRect(x * 16, y * 16, 16, 16); } } } }  private handleTileClick(tx: number, ty: number) { const clickedTile = this.sector.grid[ty]?.[tx]; if (clickedTile === undefined) return;  const sx = Math.floor(this.player.x / this.tileSize); const sy = Math.floor(this.player.y / this.tileSize); const isAdjacent = Math.abs(sx - tx) + Math.abs(sy - ty) === 1;  // 1. Adjacent Drone Strike const targetDrone = this.drones.find((d) => d.hp > 0 && d.gx === tx && d.gy === ty); if (targetDrone && isAdjacent) { const overloaded = this.ram >= 10; const dmg = overloaded ? 20 : 12; if (overloaded) this.ram -= 10; targetDrone.hp -= dmg; this.drawDroneHp(targetDrone); CyberAudio.playPlasmaSlash(overloaded);  if (targetDrone.hp <= 0) { targetDrone.sprite.destroy(); targetDrone.hpBar.destroy(); this.events.emit('hud-log', `${targetDrone.id} NEUTRALIZED`);
      } else {
        this.events.emit('hud-log', `HIT ${targetDrone.id} FOR${dmg} DMG`);
      }
      this.endPlayerTurn(sx, sy);
      return;
    }

    // 2. Adjacent Locked Blast Door
    if (clickedTile === TileType.BLAST_DOOR_LOCKED && isAdjacent) {
      if (this.keycards.has('SEC_KEY_ALPHA')) {
        this.sector.grid[ty][tx] = TileType.BLAST_DOOR_OPEN;
        this.updatePathfinderGrid();
        this.drawSectorTiles();
        CyberAudio.playBlastDoorOpen();
        this.events.emit('hud-log', 'BLAST DOOR UNLOCKED [SEC_KEY_ALPHA]');
      } else {
        CyberAudio.playAccessDenied();
        this.events.emit('hud-log', 'ACCESS DENIED: REQUIRES ALPHA KEYCARD');
      }
      return;
    }

    // 3. Adjacent Mainframe Terminal -> ICE Breaker Minigame
    if (clickedTile === TileType.TERMINAL && isAdjacent) {
      this.isHacking = true;
      this.iceModal.open('TERMINAL', ({ success }) => {
        this.isHacking = false;
        if (success) {
          this.ram = Math.min(100, this.ram + 25);
          this.sectorLevel++;
          this.pathGraphics.clear();
          CyberAudio.playHackSuccess();
          this.loadNewSector();
        } else {
          this.bio = Math.max(0, this.bio - 15);
          CyberAudio.playDamageShock();
          this.emitVitals();
          this.events.emit('hud-log', 'ICE SHOCK! -15 BIO');
        }
      });
      return;
    }

    // 4. A* Tactical Move
    this.pathfinder.findPath(sx, sy, tx, ty, (path) => {
      if (!path || path.length < 2) return;
      this.renderPathPreview(path);

      const step = path[1];
      this.tweens.add({
        targets: this.player,
        x: step.x * this.tileSize + 8,
        y: step.y * this.tileSize + 8,
        duration: 110,
        onComplete: () => this.onStepComplete(step.x, step.y),
      });
    });
    this.pathfinder.calculate();
  }

  private renderPathPreview(path: { x: number; y: number }[]) {
    this.pathGraphics.clear();
    this.pathGraphics.lineStyle(3, 0xff8c24, 0.9);
    this.pathGraphics.beginPath();
    path.forEach((node, idx) => {
      const px = node.x * 16 + 8;
      const py = node.y * 16 + 8;
      if (idx === 0) this.pathGraphics.moveTo(px, py);
      else this.pathGraphics.lineTo(px, py);
    });
    this.pathGraphics.strokePath();
  }

  private onStepComplete(gx: number, gy: number) {
    CyberAudio.playStep();

    const coordKey = `${gx},${gy}`;
    if (this.keycardSprites.has(coordKey)) {
      this.keycardSprites.get(coordKey)!.destroy();
      this.keycardSprites.delete(coordKey);
      this.keycards.add('SEC_KEY_ALPHA');
      CyberAudio.playKeycardPickup();
      this.events.emit('item-acquired', { id: 'SEC_KEY_ALPHA', name: 'Alpha Keycard' });
      this.events.emit('hud-log', 'ACQUIRED: ALPHA KEYCARD');
    }

    this.endPlayerTurn(gx, gy);
  }

  private endPlayerTurn(playerGx: number, playerGy: number) {
    this.droneAI.setGrid(this.sector.grid);
    this.droneAI.stepDrones(
      this.drones,
      playerGx,
      playerGy,
      (dmg, drone) => {
        this.bio = Math.max(0, this.bio - dmg);
        this.ram = Math.max(0, this.ram - 5);
        CyberAudio.playDamageShock();
        this.events.emit('hud-log', `${drone.id} FIRED: -${dmg} BIO`);
        if (this.bio <= 0) {
          this.events.emit('hud-log', 'FLATLINED — REBOOTING SECTOR');
          this.bio = 95;
          this.ram = 100;
          this.sectorLevel = 1;
          this.pathGraphics.clear();
          this.loadNewSector();
        }
      },
      (drone) => {
        drone.sprite.setPosition(drone.gx * this.tileSize + 8, drone.gy * this.tileSize + 8);
        this.drawDroneHp(drone);
      }
    );
    this.emitVitals();
  }

  private drawDroneHp(drone: DroneEntity) {
    drone.hpBar.clear();
    if (drone.hp <= 0) return;
    const pct = Math.max(0, drone.hp / drone.maxHp);
    drone.hpBar.fillStyle(0xff2a55, 1);
    drone.hpBar.fillRect(drone.sprite.x - 6, drone.sprite.y - 10, 12 * pct, 2);
  }

  private emitVitals() {
    this.events.emit('vitals-updated', { bio: this.bio, ram: this.ram });
  }
}
```

### `src/scenes/UIScene.ts`
```ts
import Phaser from 'phaser';
import { CyberAudio } from '../systems/CyberAudio';

export class UIScene extends Phaser.Scene {
  constructor() {
    super('UIScene');
  }

  create() {
    const frame = this.add.graphics();

    frame.lineStyle(4, 0x7c7484, 1);
    frame.strokeRect(16, 44, 636, 616);
    frame.strokeRect(677, 74, 246, 246);
    frame.strokeRect(677, 420, 246, 246);

    const bioText = this.add.text(130, 14, 'BIO: 95/100', {
      fontFamily: 'monospace',
      fontSize: '18px',
      color: '#ff3b6b',
    });
    const ramText = this.add.text(380, 14, 'RAM: 100/100', {
      fontFamily: 'monospace',
      fontSize: '18px',
      color: '#00f0ff',
    });

    this.add.text(725, 42, '> Mini-Map <', {
      fontFamily: 'monospace',
      fontSize: '20px',
      color: '#e2e8f0',
    });
    this.add.text(720, 388, '> Inventory <', {
      fontFamily: 'monospace',
      fontSize: '20px',
      color: '#e2e8f0',
    });

    const logText = this.add.text(682, 342, 'SYSTEM READY', {
      fontFamily: 'monospace',
      fontSize: '12px',
      color: '#a3e635',
      wordWrap: { width: 236 },
    });

    const startX = 689;
    const startY = 432;
    const slotSize = 54;
    for (let row = 0; row < 4; row++) {
      for (let col = 0; col < 4; col++) {
        frame.fillStyle(0x181524, 1);
        frame.fillRect(startX + col * 56, startY + row * 56, slotSize, slotSize);
        frame.lineStyle(2, 0x4a4458, 1);
        frame.strokeRect(startX + col * 56, startY + row * 56, slotSize, slotSize);
      }
    }

    const actions = ['HACK', 'MOD', 'JACK OUT'];
    actions.forEach((label, idx) => {
      const btnX = 110 + idx * 145;
      const btn = this.add.rectangle(btnX, 682, 125, 36, 0x3b3649)
        .setStrokeStyle(2, 0xa39eb0)
        .setInteractive({ useHandCursor: true });

      this.add.text(btnX, 682, label, {
        fontFamily: 'monospace',
        fontSize: '15px',
        color: '#ffffff',
      }).setOrigin(0.5);

      btn.on('pointerdown', () => logText.setText(`ACTION: ${label}`)); });  const sfxBtn = this.add.rectangle(535, 682, 76, 36, 0x3b3649) .setStrokeStyle(2, 0xa39eb0) .setInteractive({ useHandCursor: true }); const sfxLabel = this.add.text(535, 682, 'SFX:ON', { fontFamily: 'monospace', fontSize: '13px', color: '#00f0ff', }).setOrigin(0.5); sfxBtn.on('pointerdown', () => { const muted = CyberAudio.toggleSfx(); sfxLabel.setText(muted ? 'SFX:OFF' : 'SFX:ON'); sfxLabel.setColor(muted ? '#94a3b8' : '#00f0ff'); });  const bgmBtn = this.add.rectangle(618, 682, 76, 36, 0x3b3649) .setStrokeStyle(2, 0xa39eb0) .setInteractive({ useHandCursor: true }); const bgmLabel = this.add.text(618, 682, 'BGM:ON', { fontFamily: 'monospace', fontSize: '13px', color: '#ff2a85', }).setOrigin(0.5); bgmBtn.on('pointerdown', () => { CyberAudio.startBasslineLoop(); const muted = CyberAudio.toggleBgm(); bgmLabel.setText(muted ? 'BGM:OFF' : 'BGM:ON'); bgmLabel.setColor(muted ? '#94a3b8' : '#ff2a85'); });  const dungeon = this.scene.get('DungeonScene'); const sectorBadge = this.add.text(36, 62, 'SECTOR 01', { fontFamily: 'monospace', fontSize: '18px', backgroundColor: '#241b35', padding: { x: 10, y: 4 }, color: '#00f0ff', });  dungeon.events.on('sector-changed', (lvl: number) => { sectorBadge.setText(`SECTOR ${String(lvl).padStart(2, '0')}`);
    });

    dungeon.events.on('item-acquired', () => {
      this.add.rectangle(startX + 27, startY + 27, 28, 18, 0xfacc15)
        .setStrokeStyle(2, 0xffffff);
    });

    dungeon.events.on('vitals-updated', ({ bio, ram }: { bio: number; ram: number }) => {
      bioText.setText(`BIO: ${bio}/100`); ramText.setText(`RAM: ${ram}/100`);
    });

    dungeon.events.on('hud-log', (msg: string) => {
      logText.setText(msg);
    });
  }
}
```

---

## 7. Verification & Surge.sh Deployment Checklist
1. **Type-check & Build:** Run `npm run build` (`tsc && vite build`) and confirm zero TypeScript or bundler errors.
2. **Smoke Test Gameplay:**
   * Click floor/corridor tiles to verify A* path preview and step movement + synth step SFX + dark-synth bassline start.
   * Locate the gold keycard, pick it up, confirm it appears in Slot 0 of the 4x4 Inventory grid, and verify `SEC_KEY_ALPHA` unlocks adjacent crimson blast doors.
   * Engage an adjacent pink drone to verify plasma slash damage, RAM cost, drone HP bar updates, and turn-based drone pursuit/attacks.
   * Reach an adjacent cyan terminal to trigger the ICE-Breaker modal, verify bassline ducking while open, and confirm success advances the sector while failure deducts `15 BIO`.
3. **Deploy to Surge.sh:** Run `npm run deploy` (or `npx surge ./dist`), authenticate with Surge if prompted, and verify the live `.surge.sh` URL loads all scripts and assets cleanly.
