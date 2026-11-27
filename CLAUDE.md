# CLAUDE.md — Dexi Hacking Module (`hacking-module` branch)

This branch adds a **cybersecurity learning module** to the Dexi simulator: markdown lessons
that high school students follow, plus (later) hands-on labs that run against the simulated
drone. The rest of the repo is the existing DEXI SITL stack. Leave it alone unless a task
says otherwise.

**Current phase: 1, the content structure.** The first goal is an app where a new class is
added by dropping markdown files into a folder, with no code changes. Don't build labs, a
judge or GCS integration until Phase 1 is done and approved.

---

## 1. Context

- **Audience:** high school students new to security. Labs are CTF-style, like Hack The
  Box, but much easier on average.
- **Story:** the simulated Dexi is in the air. The student breaches it and lands it, which
  is capturing the flag.
- **Curriculum rules** (from the project outline, non-negotiable):
  1. An **ethics / authorization / code-of-conduct** module comes first: only attack what
     you are authorized to attack.
  2. **Linux and networking fundamentals** come before any hacking content.
  3. Each lesson or challenge teaches **one concept**, with built-in hints. Write-ups are
     released afterwards.
- Live drone attacks (for example MAVLink) happen **only in the simulator**, never against
  real hardware.
- A separate, later effort is the head-to-head competition at AVR (challenge servers, judge
  server, real drone). This module should not depend on it. Keep the lab and flag formats
  general enough that the judge could reuse them.

## 2. How the existing repo fits

| Piece | Where | Notes |
|---|---|---|
| GCS (web dashboard) | `web-dashboard` service, image `droneblocks/dexi-droneblocks:<tag>`, port 80 → 3000 | **The source is not in this repo.** It is a Nuxt app (see the `NUXT_PUBLIC_*` env vars) in a separate GCS repo. |
| PX4 SITL | `px4-sitl`, 172.20.0.4 | Flight controller. |
| mavlink-router | `mavlink-router`, 172.20.0.9 | Fans out MAVLink. Host ports 5760/tcp, 14550/udp, 14540/udp. |
| mavlink2rest | `mavlink2rest`, 172.20.0.10, port 8088 | REST/WebSocket MAVLink, used by the GCS. |
| ROS 2 + rosbridge | `ros2-dev`, 172.20.0.2, ports 9090 / 9999 | Workspace in `dexi_ws/`. |
| 3D sim | `sim-env`, 172.20.0.7, port 1337 | three.js environments. |
| Node-RED | `node-red`, 172.20.0.6, port 1880 | |

All services share `dexi-network` (172.20.0.0/16) with **pinned IPs**. Don't take an IP or
host port that is already in use.

### Decision: build the module here, ready to move into the GCS

The GCS source isn't available from this repo, so the module is built as its own app in
`dexi-hacking/`, run by an **overlay compose file**. Use the same stack as the GCS
(**Nuxt 3 / Vue 3 / TypeScript**) and keep the content loader and the UI components
self-contained, so the module can later become a Nuxt layer or a set of pages inside the GCS.
Until then, the GCS links to it.

- Don't edit pinned image tags or services in `docker-compose.yml`. Add
  `docker-compose.hacking.yml` instead.
- Don't touch the git submodules (`dexi_ws/src/dexi_bringup`, `node-red-dexi`,
  `dexi-mavsdk`, `dexi-mavsdk-basics`).
- Releases follow `RELEASE.md`. Nothing here ships to students until it is released.

## 3. Phase 1 target layout

```
dexi-hacking/
├── app/                      # Nuxt 3 app (pages, components, composables)
│   ├── pages/
│   │   ├── index.vue                       # course catalog
│   │   └── [course]/[module]/[lesson].vue  # lesson reader
│   ├── components/           # LessonView, Sidebar, Hint, Callout, Terminal, ProgressBadge
│   └── composables/          # useCourses(), useProgress()
├── server/
│   └── content/              # loader + schema validation (build time and server side only)
├── content/                  # ← AUTHORS ONLY TOUCH THIS FOLDER
│   └── courses/
│       └── intro-to-drone-hacking/
│           ├── course.yml
│           ├── 00-ethics-and-rules/
│           │   ├── module.yml
│           │   ├── 01-code-of-conduct.md
│           │   └── 02-authorization.md
│           ├── 01-linux-fundamentals/
│           │   ├── module.yml
│           │   └── 01-the-shell.md
│           └── 02-networking-fundamentals/
│               └── ...
├── labs/                     # Phase 2: one folder per lab (contract in §6)
├── scripts/
│   └── validate-content.ts   # schema + link checker, run in CI
├── Dockerfile
└── package.json
docker-compose.hacking.yml    # overlay that adds the `hacking` service
```

### Adding a class (this must stay true)

1. Make a folder under `content/courses/`, with a `course.yml`.
2. Inside it, make one folder per module (`NN-slug/`) with a `module.yml`.
3. Inside each module, add lessons as `NN-slug.md`.
4. Run `npm run validate`. The class then shows up in the catalog. **No code changes.**

The `NN-` prefix sets the order and is stripped from the URL slug
(`/intro-to-drone-hacking/linux-fundamentals/the-shell`).

## 4. Content schema

Validate everything with **zod** in `server/content/schema.ts`. The validator and the app
use the same schema. A file that doesn't validate fails `npm run validate` and the build,
with a message that names the file and the field.

**`course.yml`**
```yaml
title: Intro to Drone Hacking
summary: Learn how attackers think by breaching a simulated Dexi drone.
level: beginner            # beginner | intermediate | advanced
audience: high-school
estimated_hours: 12
published: true            # false hides the course outside dev mode
```

**`module.yml`**
```yaml
title: Linux Fundamentals
summary: Navigate a Linux system from the command line.
requires: [ethics-and-rules]   # module slugs that must be finished first (soft lock)
```

**Lesson frontmatter (`NN-slug.md`)**
```yaml
---
title: The Shell
summary: Open a terminal and run your first commands.
duration_min: 20
difficulty: 1              # 1–5
objectives:
  - Explain what a shell is
  - Use ls, cd, pwd and cat
concept: linux-shell       # the ONE concept this lesson teaches
lab: null                  # lab id from labs/ (Phase 2), or null
tags: [linux]
---
```

### Markdown authoring rules

Write in **GitHub-flavored markdown that reads correctly on GitHub too**, so authors can
check a lesson without running the app:

- Callouts use GitHub alert syntax: `> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`,
  `> [!IMPORTANT]`. The app renders them as styled callouts.
- Hints use `<details><summary>Hint 1</summary> ... </details>`. The app renders them as
  hint buttons and records when one is opened.
- Commands the student types use fenced ```` ```bash ```` blocks, which get a copy
  button. Sample output uses ```` ```text ````.
- Images go next to the lesson in `assets/`, linked by relative path.
- Links to other lessons use relative `.md` paths. The validator checks them and the app
  rewrites them into routes.
- **No raw HTML** besides `<details>`/`<summary>`. Sanitize rendered output.
- **Never put a flag, password or solution in a lesson file.** Flags belong to labs
  (§6), which keep them server-side.

## 5. App behavior (Phase 1)

- **Catalog:** courses, then modules, then lessons, with summary, duration and difficulty.
- **Lesson reader:** rendered markdown, an objectives box, prev/next, and a sidebar with the
  module outline.
- **Progress:** "mark complete" per lesson, kept in `localStorage` for now (wrap it in
  try/catch, since storage can be missing). Put it behind `useProgress()` so a server
  backend can replace it later.
- **Soft locks:** a module whose `requires` aren't complete shows a banner but stays
  readable. The ethics module is required for anything that has a lab.
- **Dev mode** (`npm run dev`) shows `published: false` courses and reloads when content
  changes.
- Match the GCS look (DroneBlocks branding, dark UI) where possible, but keep the styling
  in this app.

## 6. Labs contract (Phase 2, design now, build later)

Each lab is `labs/<lab-id>/`:

```
labs/mavlink-eavesdrop/
├── lab.yml
├── compose.yml        # extra containers; joins the isolated lab network only
├── flag.txt           # gitignored in real labs; generated at setup
└── writeup.md         # hidden until the lab is marked released
```

```yaml
# lab.yml
id: mavlink-eavesdrop
title: Eavesdropping on MAVLink
difficulty: 2
concept: mavlink-telemetry
targets: [mavlink-router]       # sim services the lab may touch
setup: ./setup.sh               # starts containers, plants the flag
reset: ./reset.sh               # brings the sim back to its starting state (restart PX4, drone over tag 0)
success:                        # how the lab is solved
  type: flag                    # flag | drone_state
  # drone_state example: { landed: true, within_m_of_tag: { tag: 0, m: 0.5 } }
writeup_released: false
```

Lab rules:
- Flag format: `DEXI{...}`. Flags are generated per instance and checked **server-side**.
  They never go into the client bundle or the git history.
- Lab containers go on a dedicated `dexi-lab-net` network. Expose to them only the sim
  services listed in `targets`. Nothing in a lab may reach the host or the internet.
- A "breach and land it" lab counts as solved when the judge logic sees the sim drone landed
  (from mavlink2rest or rosbridge), not when the student says it landed.
- `reset` must always return the sim to a clean state. Reuse the approach
  `tools/release-check` takes (restart PX4 so the drone starts over tag 0 with a full
  battery).
- Before adapting anything from Damn Vulnerable Drone, check its license and note the
  attribution in the lab folder.

## 7. Commands

```bash
# App development
cd dexi-hacking
npm install
npm run dev          # http://localhost:3100
npm run validate     # schema + link check over content/
npm run build

# Run with the sim stack
docker compose -f docker-compose.yml -f docker-compose.hacking.yml up -d
# module: http://localhost:3100    GCS: http://localhost
```

The `hacking` service uses host port **3100** and IP **172.20.0.20** on `dexi-network`.
Both are free in the base stack. Check `docker-compose.*.yml` before changing either.

## 8. Working agreements for Claude

- Phase 1 is done when: two sample modules exist (ethics, Linux) with real starter
  lessons, the validator catches a bad frontmatter field and a broken link, and a new
  course folder appears in the catalog with no code changes.
- Keep content and code separate. Touching `app/` or `server/` to add a lesson is a bug in
  the structure.
- Lesson text is for high school students. Use plain language, define every term the first
  time it appears, and keep one concept per lesson.
- Every offensive technique a lesson teaches comes with the authorization reminder and
  happens against the sim or lab containers only.
- Add tests for the content loader and schema (vitest). UI tests are optional in Phase 1.
- Ask before adding a database, auth, or anything that changes how the GCS is deployed.

## 9. Open questions

- Where is the GCS source repo? Can this module go in as a Nuxt layer, or does it stay a
  linked service?
- Will student progress need to sync to my.droneblocks.io accounts? This decides the
  `useProgress()` backend.
- Do cloud sim launches need the hacking service in the release bundle
  (`tools/release-bundle.sh`)?
