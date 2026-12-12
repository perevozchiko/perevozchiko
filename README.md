<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,55:3b4a8c,100:70a5fd&height=230&section=header&text=Andrei%20Perevozchikov&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=C%2B%2B%20engineer%20%E2%80%A2%20performance%20%E2%80%A2%20tooling%20%E2%80%A2%20AI-assisted%20development&descSize=18&descAlignY=60&animation=fadeIn" width="100%" alt="Andrei Perevozchikov">

<a href="https://github.com/perevozchiko">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=21&duration=3500&pause=900&color=70A5FD&center=true&vCenter=true&width=640&lines=C%2B%2B+engineer%2C+7+years+in+production;Profiling+on+real+devices;Tools+that+remove+manual+work;Open-source+tools+for+AI+coding+agents" alt="Typing intro">
</a>

<br><br>

<img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/location.svg" alt="Location: Novi Sad, Serbia">
<img src="https://komarev.com/ghpvc/?username=perevozchiko&label=Profile%20views&color=70a5fd&style=for-the-badge" alt="Profile views">

</div>

<br>

## 👋 About me

```cpp
struct Developer {
    std::string_view location = "Novi Sad, Serbia 🇷🇸";
    std::string_view role     = "C++ tech lead, mobile games (iOS / Android)";
    std::array focus {
        "performance on real devices",
        "production crashes",
        "shared C++ modules and build systems",
        "tooling and AI-assisted development",
    };
    std::string_view before   = "client-server UAV control software, C++ / Qt on Linux";
    std::array building {
        "patchwright: binary delta patches for game updates, C++23",
        "cpp-event-store: a C++20 TCP event log for Linux",
        "secretguard: keeps secrets away from AI coding agents, C++20",
        "HotPath: 11 free C++ performance skills for Claude Code",
    };
    std::array side_projects { "Rust", "Go", "Swift" };
};
```

<br>

## 🧰 Tech stack

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=cpp,c,python,lua,bash,rust,go,swift,ts&perline=9&theme=dark" alt="C++, C, Python, Lua, Bash, Rust, Go, Swift, TypeScript">

**Frameworks, data & tools**

<img src="https://skillicons.dev/icons?i=cmake,qt,linux,apple,git,githubactions,sqlite,postgres,neovim&perline=9&theme=dark" alt="CMake, Qt, Linux, macOS, Git, GitHub Actions, SQLite, PostgreSQL, Neovim">

</div>

<br>

## ⚡ C++ at work

- **Performance:** profile every release with Tracy on low-end phones; raised average FPS on a Samsung Galaxy S8 from 17 to 21 (+23%).
- **Shared modules:** integrated a cross-project C++ library through versioned contracts and adapters, and took it from v16 to v21.
- **Production crashes:** investigate crashes from Sentry; one fix stopped a crash that had hit about 200 players.
- **Tooling:** a content-porting pipeline built with an AI coding agent cut porting from one or two weeks to two or three days.

<br>

## 🧩 Open-source C++

### 📦 [patchwright](https://github.com/perevozchiko/patchwright)

<img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/cpp23.svg" alt="C++23"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/cmake.svg" alt="CMake"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/github-actions.svg" alt="GitHub Actions">

<a href="https://github.com/perevozchiko/patchwright"><img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/covers/patchwright.png" alt="patchwright: patch build time on a 262 MiB asset pack, 4.3 s against 8.6 s for xdelta3 and 258 s for bsdiff" width="100%"></a>

Binary delta patches for game updates, asset packs and firmware. When a large asset pack changes by a few files, players download a small patch instead of the whole pack, and the client rebuilds the new version and verifies it byte for byte.

- **Content-defined chunking** (Gear rolling hash, FastCDC-style) finds edited, moved and reordered data.
- **Byte-exact match extension:** a patch carries only what changed, 0.01% of a 12.4 MiB archive in the sample test.
- **Whole build directories:** one patch updates a full game or firmware build; unchanged files cost a few bytes and moved files are found by content. Two numpy releases (52 MiB, 819 files) differ by a 324 KiB patch.
- **Built for large files:** memory-mapped inputs, streaming apply and zstd-compressed patches. On a 262 MiB asset pack it builds the patch in 4.3 s, against 8.6 s for xdelta3 and 258 s for bsdiff, with the least memory ([benchmarks](https://github.com/perevozchiko/patchwright#measured)).
- **Safe to apply:** bounds-checked parser, `std::expected` errors, size and hash verification, tests against truncated and corrupted patches.
- **CI and releases** on GCC, Clang, Apple Clang and MSVC, plus an AddressSanitizer and UBSan build; [prebuilt binaries](https://github.com/perevozchiko/patchwright/releases) for Linux, macOS and Windows.

### 🔐 [secretguard](https://github.com/perevozchiko/secretguard)

<img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/cpp20.svg" alt="C++20"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/claude-code.svg" alt="Claude Code"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/github-actions.svg" alt="GitHub Actions">

<a href="https://github.com/perevozchiko/secretguard"><img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/covers/secretguard.png" alt="secretguard blocking cat .env, grep -r and environment dumps while allowing docker --env-file and builds" width="100%"></a>

Keeps your secrets away from AI coding agents on macOS and Linux. One `cat .env` or `env` and API keys end up in the model's context; secretguard is a small native hook in front of the agent's tools that stops it and leaves ordinary work alone.

- **Blocks secret reads however they are spelled:** quoting, globs, symlinks, variables, `bash -c`, `eval`, `python -c` and recursive greps that would sweep `.env` in.
- **Knows your real secrets:** stores only salted SHA-256 fingerprints and recognises those exact values in files, commands, URLs, tool output and prompts.
- **Fails closed and protects itself:** a single C++20 binary with no dependencies, about 4 ms per tool call, tested in CI on Linux and macOS.

### 🔥 [HotPath](https://github.com/perevozchiko/cpp-hotpath-skills)

<img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/claude-code.svg" alt="Claude Code"> <img src="https://img.shields.io/badge/license-MIT-1a1b27?style=flat-square" alt="MIT">

<a href="https://github.com/perevozchiko/cpp-hotpath-skills"><img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/covers/hotpath.png" alt="HotPath: 11 free C++ performance skills for Claude Code" width="100%"></a>

Eleven free Claude Code skills that make the agent work like a C++ performance engineer: measure first, find the real hotspot, fix it, prove it with numbers. Profiling with perf, callgrind, Instruments, simpleperf and Tracy, honest microbenchmarks, allocation hunting, data layout, frame budgets, sanitizers, crash triage, build time and Qt threading.

<br>

## 🛒 Guides and skill packs

Paid material from the same C++ work, on [Gumroad](https://andreytransport.gumroad.com).

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://andreytransport.gumroad.com/l/mobile-game-performance-cpp"><img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/covers/guide-mobile-perf.png" alt="Mobile Game Performance in C++" width="100%"></a>
      <p><b>Mobile Game Performance in C++.</b> Field guide with runnable code: frame budgets, allocations, data layout, job systems, thermal limits.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://andreytransport.gumroad.com/l/tech-lead-os"><img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/covers/tech-lead-os.png" alt="Tech Lead OS for Claude Code" width="100%"></a>
      <p><b>Tech Lead OS for Claude Code.</b> Skills, commands and reviewer agents for PR review, CI log triage, onboarding, tech debt and flaky tests.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://andreytransport.gumroad.com/l/cpp-shipping-pack"><img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/covers/cpp-shipping-pack.png" alt="C++ Shipping Pack" width="100%"></a>
      <p><b>C++ Shipping Pack.</b> 4 Claude Code skills: Qt 5 to Qt 6 port, JNI bridge doctor, legacy C++ safety net, lockstep desync hunter.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://andreytransport.gumroad.com/l/ticksafe-godot"><img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/covers/ticksafe-godot.png" alt="TickSafe for Godot 4" width="100%"></a>
      <p><b>TickSafe for Godot 4.</b> Lives, chest timers and daily rewards that keep working when players change the phone's clock.</p>
    </td>
  </tr>
</table>

<br>

## 🚀 Side projects

Native, local-first apps I build in my own time.


### 🗂 [MLoCraft](https://github.com/perevozchiko/mlocraft)

<img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/rust.svg" alt="Rust"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/egui.svg" alt="egui"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/swiftui.svg" alt="SwiftUI"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/sqlite.svg" alt="SQLite"> <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/postgresql.svg" alt="PostgreSQL">

Keyboard-driven hierarchical task manager and outliner for GTD: unlimited nesting, computed next actions, task dependencies, recurrence, contexts with schedules, saved views and dashboards.

> 🖥 Desktop app &nbsp;•&nbsp; ⌨️ Scriptable CLI &nbsp;•&nbsp; 🔄 Self-hosted sync server &nbsp;•&nbsp; 📱 Early iPhone client

<a href="https://github.com/perevozchiko/mlocraft">
  <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/demos/mlocraft.gif" alt="MLoCraft tour: the outline with the task inspector, Active Actions and actions grouped by context" width="100%">
</a>

<br>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💰 <a href="https://github.com/perevozchiko/budget-tinker">BudgetTinker</a></h3>
      <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/rust.svg" alt="Rust">
      <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/egui.svg" alt="egui">
      <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/sqlite.svg" alt="SQLite">
      <p>Native desktop budgeting with envelope categories, transaction tracking, reports and imports. Everything is stored locally.</p>
    </td>
    <td width="50%" valign="top">
      <h3>📈 <a href="https://github.com/perevozchiko/capital-tracker">Capital Tracker</a></h3>
      <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/go.svg" alt="Go">
      <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/sqlite.svg" alt="SQLite">
      <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/badges/web-ui.svg" alt="Web UI">
      <p>Net-worth tracking without the busywork: record balances once a month and watch your capital change over time.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/perevozchiko/budget-tinker">
        <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/demos/budgettinker.gif" alt="BudgetTinker tour: accounts, Available to Budget and the monthly budget table" width="100%">
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/perevozchiko/capital-tracker">
        <img src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/master/assets/demos/capital-tracker.gif" alt="Capital Tracker demo: dashboard, monthly balances, accounts, income, recurring expenses and FX rates" width="100%">
      </a>
    </td>
  </tr>
</table>

<br>

## 📦 More projects

| | Project | Description | Stack |
| :---: | :--- | :--- | :--- |
| 🗄 | [cpp-event-store](https://github.com/perevozchiko/cpp-event-store) | TCP event log for Linux: epoll networking, worker pool with backpressure, WAL with crash recovery (in progress) | `C++20` · `Linux` |
| 📐 | [Graphic Plotter](https://github.com/perevozchiko/graphic-plotter) | Function graph plotter with an expression parser | `C++` · `Qt` |
| 🪖 | [Battle City](https://github.com/perevozchiko/battle-city) | Remake of the classic tank game | `C++` · `SFML` |
| 🤖 | [Taskvoy](https://github.com/perevozchiko/taskvoy) | Task board for AI agents: agents take tasks, a reviewer agent checks each report against the acceptance criteria | `Go` |
| 🥗 | [NoviFood](https://github.com/perevozchiko/novifood) | Simple nutrition tracker for calories, meals and healthy habits | `TypeScript` |
| ⚙️ | [nvim-config](https://github.com/perevozchiko/nvim-config) · [dotfiles](https://github.com/perevozchiko/dotfiles) | My Neovim setup in Lua and shell configuration | `Lua` · `Shell` |

<br>

## 📊 GitHub stats

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=perevozchiko&theme=tokyonight" width="49%" alt="GitHub stats">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=perevozchiko&theme=tokyonight&timeZone=Europe/Belgrade" width="49%" alt="Commits by hour of day">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=perevozchiko&theme=tokyonight" width="49%" alt="Top languages by commit">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=perevozchiko&theme=tokyonight" width="49%" alt="Top languages by repository">

<img src="https://streak-stats.demolab.com?user=perevozchiko&theme=tokyonight&hide_border=true&border_radius=4.5&date_format=j%20M%5B%20Y%5D" width="72%" alt="GitHub contribution streak">

</div>

<br>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/perevozchiko/perevozchiko/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/perevozchiko/perevozchiko/output/github-snake.svg">
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/perevozchiko/perevozchiko/output/github-snake-dark.svg" width="100%">
</picture>

<br><br>

[**All repositories →**](https://github.com/perevozchiko?tab=repositories)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:70a5fd,45:3b4a8c,100:1a1b27&height=120&section=footer" width="100%" alt="">
