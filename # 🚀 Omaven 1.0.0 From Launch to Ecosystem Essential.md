# # 🚀 Omaven 1.0.0: From Launch to Ecosystem Essential

v1.0.0 Released
Security Baselines Passed
Public Marketplace Listing

Congratulations on getting Omaven into the Omarchy Plugin Marketplace!

Now comes the interesting part: turning a successfully published plugin into something people discover, install, use regularly, and recommend to others.

My recommendation is to treat the next 90 days as a structured adoption campaign, with three priorities:

1. Reliability first: Make Omaven easy to install, troubleshoot, update, and trust.

2. Discoverability second: Show users exactly why integrating Aven with Omarchy improves their workflow.

3. Community third: Turn early users into contributors, testers, and advocates.

⠀
The goal isn't simply maximizing GitHub stars. It's making Omaven a dependable part of people's Omarchy setups.

## 1. Your 90-day roadmap

## 01

Week 1
Stabilize and polish

Verify installation on clean Omarchy systems, fix first-run friction, document dependencies, and establish support channels.

Goal: Reliable first experience

## 02

Weeks 2–3
Make Omaven discoverable

Improve README presentation, record demonstrations, publish launch announcements, and connect with the Omarchy community.

Goal: Initial adoption and actionable feedback

## 03

Weeks 4–6
Build a predictable release process

Automate testing, establish versioning rules, publish changelogs, and begin shipping improvements based on user reports.

Goal: Safe, repeatable updates

## 04

Weeks 7–12
Grow the ecosystem

Encourage contributions, evaluate feature requests, improve compatibility, and publish usage guides.

Goal: Sustainable community adoption

## 2. Immediate priorities: the first seven days

Here is the checklist I'd use for Omaven specifically.

Launch readiness checklist

0/8

Verify clean installation

Install on a fresh Omarchy system and document every required dependency.

Test the Aven TUI launcher

Verify terminal spawning, working directory, error reporting, and behavior when Aven is missing.

Test cloud synchronization

Confirm startup, authentication handoff, sync failures, and recovery behavior.

Document uninstall and rollback

Make it clear what is removed and what user data is preserved.

Polish the README

Add screenshots, a short demo, requirements, troubleshooting, and a direct marketplace link.

Configure GitHub issue templates

Create separate bug report, feature request, and compatibility report templates.

Publish a v1.0.0 release

Tag the reviewed commit, attach release notes, and record its exact commit SHA.

Set up automated checks

Run shell linting, manifest validation, security checks, and smoke tests where supported.

Copy checklist
The Aven terminal launcher deserves particular attention. You encountered a terminal-opening issue during testing, so I'd make this a release-blocking regression test rather than treating it as a minor UI bug.

## 3. Establish a secure update strategy

This is especially important because Omaven has already passed marketplace review.

The marketplace distinguishes between a verified listing snapshot and newer upstream commits. Its current documented process requires a newer commit to pass compatibility checks, security review, maintainer approval, testing, and deployment before the listing is updated.

GitHub+1
Crucially, the marketplace warns that standard Git-based installation and updates may pull mutable upstream code rather than the exact reviewed commit. Passing the baseline does not mean future commits are automatically verified.

### Recommended release pipeline

Feature branch / Pull request

Review code and document behavior changes
Automated validation

ShellCheck, manifest checks, security scans, tests
Clean-system integration testing

Install, launch, sync, update, uninstall
Versioned GitHub release

Tag commit and publish changelog
Marketplace re-verification

Submit exact commit for review and approval

Use semantic versioning as a release convention:

| Version | Purpose | Example |
|---|---|---|
| `1.0.1` | Bug fix | Repair Aven TUI launching | 
| `1.1.0` | New functionality | Add a new supported Aven workflow | 
| `2.0.0` | Breaking change | Replace configuration or integration contracts | 

For a small project, a reasonable initial cadence is monthly feature releases, with critical fixes released as needed. Avoid shipping changes just to satisfy a calendar.

One additional safeguard: keep release tags immutable, protect the main branch, and avoid automatically publishing unreviewed commits to the default branch when possible.

## 4. Promotion: show the experience, not just the plugin

## Build a visual identity around Omaven

[Extra themes · The Omarchy 3 Manual · DHH](https://images.openai.com/static-rsc-4/uvDKucEva6JhXdkmvYWAzHnR1IkviAk6OlNTffN_8J2N8NNO6-8lUYo81m0aMQMR4-ixfXSiDvVXYOsvAyif9di-lBRvl0fhAAEJCYbNw6TQ0CiGKukEDjaLCBE2JLfUnSIAxSk6XWR5Qm28hvSYv6qWW9V8qW1JNKF-wfIqIKg?purpose=inline)

Real desktop demo

Show Omaven running in Omarchy
[TaskShell | Open-Launch](https://images.openai.com/static-rsc-4/9-VO8wUA-WXHNsjhUycXJXnghq7yZpOvPkOfYfNwb1OZWyTmFazKa3e44OCOXc1e5PKv2Tdy0C0Ehr5NKr5yrDQe-nhivpHuOjwu0XHPIWospbtFpgHrqxAseepTzQx4IZ91EDKoGSr5ykwlnLYqs65Rt9_znkojVcS6CJdIcH0?purpose=inline)

Workflow walkthrough

Show the Aven integration in action

Visual inspiration only. Use actual Omaven screenshots and recordings for the published materials.
I would create three promotional assets:

* A 20–30-second demo GIF or video showing the actual workflow from Omarchy to Aven.

* A polished GitHub README hero with the Omaven logo, a clear value proposition, and installation instructions.

* A short walkthrough showing setup, daily use, and troubleshooting.

The best promotional message is a concrete before-and-after demonstration of the workflow, not a feature inventory.

### Suggested launch announcement

🚀 **Omaven 1.0.0 is live!**

Omaven brings Aven integration to the Omarchy desktop, making it easier to access your workflow directly from your Linux environment.

The first public release is now listed on the official Omarchy Plugin Marketplace and has passed its required automated security baseline.

🔹 Native Omarchy integration
🔹 Aven workflow access
🔹 Open-source development
🔹 Community feedback and contributions welcome

**Explore Omaven:**
[https://omarchyplugins.com/plugin.html?id=omaven](https://omarchyplugins.com/plugin.html?id=omaven)

Bug reports, feature requests, and contributions are welcome. This is just the beginning.

#Omarchy #ArchLinux #OpenSource #LinuxDesktop

Post it where Omarchy and Aven users already gather, particularly the project's GitHub community, relevant Omarchy discussion channels, and Linux desktop communities where self-promotion is permitted. Avoid blanket cross-posting.

## 5. Build a support system that scales

For Omaven, GitHub Issues and Discussions should be sufficient initially. You don't need a Discord server, dedicated support website, or complicated infrastructure before there's demand.

Set up a few predictable workflows:

| Type | Recommended handling | Target |
|---|---|---|
| Security vulnerability | Private GitHub security advisory | Acknowledge within 24–48 hours |
| Critical breakage | High-priority issue and hotfix | Investigate within 48 hours |
| Ordinary bug | Reproducible issue template | Triage weekly |
| Feature request | Discussion before implementation | Review monthly |
| Compatibility problem | Record Omarchy/Aven versions | Add regression test |

These are suggested service targets, not promises you need to make publicly.

I'd also maintain a small compatibility matrix covering the Omarchy version, Aven version, shell/terminal dependencies, and Omaven release. This will become particularly useful when upstream changes break integrations.

## 6. Measure adoption without invasive telemetry

For an open-source desktop plugin, privacy-respecting metrics are a feature in themselves.

## Suggested 90-day targets

Planning targets, not current Omaven statistics or forecasts.

# 25+

GitHub stars

# 10+

Meaningful user reports

# 3+

External contributors or testers

# 90%

Confirmed issue resolution target

Track marketplace download counts if provided, GitHub release downloads, stars, unique contributors, issue resolution times, and reported installation failures.

Avoid equating stars with active users. A user who installs Omaven and depends on it daily is more valuable than ten people who star the repository and never run it.

## 7. A roadmap worth publishing

I'd propose the following candidate roadmap, with implementation decisions guided by feedback rather than promising features prematurely.

| Release | Focus | Candidate improvements |
|---|---|---|
| 1.0.1 | Stability | TUI launcher fixes, dependency checks, better errors |
| 1.1.0 | Usability | Improved launch controls, clearer sync status, shortcuts |
| 1.2.0 | Integration | Better configuration, Aven compatibility handling |
| 1.3.0 | Polish | Accessibility, performance, community-requested features |
| 2.0.0 | Architecture | Only if major changes genuinely require breaking compatibility |

Keep the public roadmap small enough that you can maintain it without turning your hobby project into a second job.

## 8. Three high-impact things I'd do next

First: Automate release confidence.

Build GitHub Actions checks for the manifest, shell scripts, security-sensitive command execution, and Aven integration. This reduces the chance of repeating problems already addressed during review.

Second: Record one excellent demonstration.

A 30-second screen recording showing Omaven's value will probably explain more than several pages of README text.

Third: Recruit five real testers.

Find Omarchy users with different terminal setups and Aven configurations. Ask each to install Omaven without assistance, then report where they get stuck.

### Important marketplace maintenance detail

For future versions, use the marketplace's existing verification workflow rather than assuming a GitHub release automatically updates the approved listing. The marketplace explicitly supports submitting a newer upstream commit for review.

GitHub
Useful references: [Marketplace publishing guide](https://plugins.omarchy.org/publish.html?utm_source=chatgpt.com) and [Official Omarchy plugin documentation](https://omarchy.org/manual/shell-plugins/?utm_source=chatgpt.com).

My suggested immediate milestone is Omaven 1.0.1: a stability-focused release with automated tests, improved first-run diagnostics, and a polished README. That establishes a dependable foundation before you invest heavily in promotion.

And there's a particularly promising longer-term opportunity: make Omaven the reference example of how to integrate a sophisticated external application cleanly into Omarchy. That gives the project value beyond its immediate Aven user base.