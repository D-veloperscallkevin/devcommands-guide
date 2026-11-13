# DevCommands Guide · [♥ Sponsor](https://github.com/sponsors/D-veloperscallkevin)

![DevCommands Guide: 2,000+ dev commands, one click away. Written to your terminal, never run.](docs/images/banner.png)

![2,000+ commands](https://img.shields.io/badge/commands-2%2C000%2B-0F766E?labelColor=134E4A) ![11 languages](https://img.shields.io/badge/languages-11-0F766E?labelColor=134E4A) ![Shells: PowerShell, bash, zsh and cmd](https://img.shields.io/badge/shells-PowerShell%20%C2%B7%20bash%20%C2%B7%20zsh%20%C2%B7%20cmd-0F766E?labelColor=134E4A) ![Free](https://img.shields.io/badge/price-free-0F766E?labelColor=134E4A)

Your guide to development commands inside VS Code. Pick one of 2,000+ commands for Git, npm, Docker, Python, the cloud CLIs and much more, and it is written to the terminal, ready for you to review. No more searching for flags.

- **Nothing runs by itself.** Commands are written to the terminal, never executed: you review them and press Enter.
- **Parameters made clear.** `pnpm add [Package]` shows exactly which part you choose. An input box explains it with an example and quotes your value for your shell.
- **Careful with destructive commands.** `git reset --hard`, `rm -rf` and similar ones ask for confirmation first.

| Browse by category | Every command explained |
| --- | --- |
| ![The DevCommands panel with the categories of the open project first](docs/images/panel.webp) | ![The npm category, with each parameter shown as a highlighted slot such as Package](docs/images/category.webp) |

### You choose the values

Click a command with parameters and an input box asks for each value, with an example. The command is written with your value, never run.

![Sending a command with a parameter: the input box asks for the commit message and the command is written to the terminal](docs/images/params.webp)

### Destructive commands ask first

![Confirmation before writing a destructive command, then the command written to the terminal](docs/images/destructive.webp)

### Search from the Command Palette

![Searching commands from the Command Palette, with Favorites and Recent at the top](docs/images/quick-pick.webp)

## Features

- **2,000+ commands in 156 categories**, each with a description, an example and a link to its official documentation. See [What's inside](#whats-inside).
- **Search** across all categories by name, description or tag, in English, Spanish or your VS Code display language.
- **Parameters** such as a branch or file name are asked for and quoted for your shell: PowerShell, bash, zsh or cmd.
- **Destructive commands** (`git reset --hard`, `rm -rf`…) ask for confirmation first.
- **Favorites, recent commands** with the values you typed, and **your own commands** in the settings.
- **Project detection:** the categories that fit the open project come first, together with its `package.json` scripts.
- **Command Palette search** without opening the panel.
- Available in **11 languages**.

## What's inside

| Section | Categories |
| --- | --- |
| **Languages & runtimes** | .NET, Bun, C/C++, Clojure, CMake, conda, Dart, Deno, Elixir, Erlang, Flutter, Go, Gradle, Haskell, Java, Julia, Lua, Maven, Node.js, npm, OCaml, Perl, PHP, pnpm, Poetry, Python, R, Ruby, Rust, Scala, Swift, TypeScript, uv, Version managers, Yarn, Zig |
| **Version control** | Git, GitHub CLI, GitLab CLI |
| **Frameworks** | Angular, Astro, Django, Electron, Expo, FastAPI, Ionic / Capacitor, Laravel, NestJS, Next.js, Nuxt, Rails, React Native, Spring Boot, SvelteKit, Symfony, Tauri, Vite, Vue |
| **Databases** | Alembic, Drizzle, DuckDB, MongoDB, MySQL / MariaDB, Neon, PlanetScale, PostgreSQL, Prisma, Redis, Sequelize, SQL Server, SQLite, Supabase, Turso, TypeORM |
| **Containers & infrastructure** | Ansible, Docker, Helm, k3d, kind, Kubernetes (kubectl), minikube, Packer, Podman, Pulumi, Terraform / OpenTofu, Vagrant, WSL |
| **Cloud** | AWS CLI, Azure CLI, Cloudflare (Wrangler), Deno Deploy, DigitalOcean (doctl), Firebase, Fly.io, Google Cloud CLI, Heroku, Netlify, Oracle Cloud (OCI), Railway, Render, Vercel |
| **Servers & networking** | Cloudflare Tunnel (cloudflared), curl / wget, GnuPG (gpg), jq, Network, nginx, ngrok, OpenSSL, PM2, rsync, SSH, Stripe CLI, systemd (systemctl, journalctl), tmux, yq |
| **Testing & quality** | Biome, Black, Clippy and rustfmt, Cypress, ESLint, golangci-lint, husky and lint-staged, Jest, k6, Mocha, mypy, Playwright, Prettier, pytest, Ruff, Stylelint, Vitest |
| **Game dev & mobile** | Android (adb), CocoaPods, fastlane, Godot, Unity, Unreal Engine |
| **Tools & AI** | aider, apt, Chocolatey, Claude Code, Codex CLI, dnf, Gemini CLI, GitHub Copilot CLI, Homebrew, Hugging Face (hf), Nx, Ollama, Scoop, Terminal, Turborepo, VS Code (code), winget |

Plus **My commands**: your own categories, defined in the settings (see [Custom commands](#custom-commands)).

## Usage

1. Open the **DevCommands** view in the Activity Bar. It includes more than 2,000 commands in 156 categories (see [What's inside](#whats-inside)).
2. Categories are grouped in collapsible sections (Languages & runtimes, Version control, Containers & infrastructure, Tools & AI…): click a section, or press Right and Left on it, to expand or collapse it. The panel remembers which ones you opened. Pick a category to see its commands, with a description, an example and a warning on risky ones. Or type in the search box to find commands across all categories, in English, Spanish or your VS Code display language (accents and case don't matter); press Down to jump to the results and Escape to clear the search.
3. Click a command (or press Enter or Space on it). It is **written** in the terminal but **never run**: review it, edit it if needed and press Enter yourself.
4. To keep a command at hand, click the star next to it (or press `Ctrl+D`, `Cmd+D` on macOS, while it has focus). Your favorites appear in the **Favorites** card at the top of the categories, in the order you starred them, and sync across machines with Settings Sync.
5. To use it somewhere else, click the copy button next to it (or press `Ctrl+C`, `Cmd+C` on macOS, while the command has focus). It is copied to the clipboard and nothing is sent to the terminal.
6. To read the official documentation of a command, click the book button next to it (or press `Ctrl+I`, `Cmd+I` on macOS, while it has focus). It opens in your browser; VS Code may ask you to confirm the site the first time. The search in the Command Palette has the same button.
7. To repeat a command, open the **Recent** card: it lists the last 20 commands you wrote to the terminal, with the values you typed. Sending or copying one asks for its values again, with the ones you typed already filled in: press Enter to reuse them or change them. **Clear history** empties the list.

The command goes to the active terminal. If that terminal is busy running a program (Claude Code, a dev server, a Python REPL…), it goes to the free terminal you used most recently instead; if there is no free terminal, a terminal named "DevCommands" is created. The chosen terminal gets the focus, so you can see where the command went. For commands with parameters, the example shows each one as a slot with its name (for instance `git checkout -b [Branch name]`), and an input box asks for each value first, with an example; press Escape to cancel. Values are quoted for the target shell, so spaces, quotes or `$` can't change the command. Copying asks for the same values.

Destructive commands (such as `git reset --hard` or `rm -rf`) show a confirmation dialog with the exact text before it is written or copied. To turn it off, uncheck **DevCommands: Confirm Destructive** (`devcommands.confirmDestructive`) in your user settings.

Examples follow the shell of that terminal: PowerShell, bash (also Git Bash and WSL), zsh or cmd. With no terminal open they follow your default terminal profile. The line "Terminal: …" at the top of the view shows which shell is in use (each shell in its own color), and the examples update as soon as you switch terminals. Other shells (fish, nu…) get the default profile's syntax.

The recent list, including the values you typed, is stored only on this machine (it is not synced with Settings Sync and never written to the log). Use **Clear history** to delete it.

Requires VS Code 1.99 or later.

Known limitations:

- Busy terminals are detected with VS Code's shell integration. In `cmd.exe`, or with shell integration turned off, a program started in the terminal is only detected if VS Code reports it (for example `node` or `python`); otherwise the text goes to that program. Nothing is run, but switch to a free terminal first.
- If you had already typed something in the terminal, the command is appended after it.

## Search from the Command Palette

Run **DevCommands: Search Commands** from the Command Palette (`Ctrl+Shift+P`, `Cmd+Shift+P` on macOS) to find any command without opening the panel. With an empty box it lists Favorites, Recent, your project's categories and the rest; typing uses the same search as the panel. **Enter** writes the command to the terminal without running it (asking for its values first, already filled in for Recent entries); the item buttons open its documentation, copy it or toggle it as a favorite.

It has no default shortcut. To add one, open **Keyboard Shortcuts** (`Ctrl+K Ctrl+S`), search for `devcommands.searchCommands` and assign your own.

## Project detection

When a folder is open, the categories that fit the project appear first, under **In this project** (expanded); the rest stay in their sections. DevCommands only looks at the names of the files and folders in the root of each workspace folder, ignoring case, and never reads them:

| In the root | Category |
| --- | --- |
| `.git` | Git |
| `.github` | GitHub CLI |
| `.gitlab-ci.yml`, `.gitlab` | GitLab CLI |
| `package.json`, `.nvmrc`, `.node-version` | Node |
| `pnpm-lock.yaml`, `pnpm-workspace.yaml` | pnpm |
| `package-lock.json`, `npm-shrinkwrap.json` | npm |
| `yarn.lock`, `.yarnrc.yml` | Yarn |
| `bun.lock`, `bun.lockb`, `bunfig.toml` | Bun |
| `deno.json`, `deno.jsonc`, `deno.lock` | Deno |
| `tsconfig*.json` (`tsconfig.json`, `tsconfig.build.json`…) | TypeScript |
| `.nvmrc`, `.node-version`, `.python-version`, `.sdkmanrc`, `.ruby-version`, `.tool-versions`, `mise.toml`, `.mise.toml` | Version managers |
| `pyproject.toml`, `requirements*.txt`, `setup.py`, `setup.cfg`, `Pipfile`, `.python-version` | Python |
| `poetry.lock` | Poetry |
| `uv.lock` | uv |
| `environment.yml`, `environment.yaml` | conda |
| `pom.xml`, `build.gradle`, `build.gradle.kts`, `.java-version` | Java |
| `pom.xml`, `mvnw` | Maven |
| `build.gradle`, `build.gradle.kts`, `settings.gradle`, `settings.gradle.kts`, `gradlew` | Gradle |
| `*.csproj`, `*.fsproj`, `*.sln`, `*.slnx`, `global.json` | .NET |
| `*.c`, `*.cpp`, `*.h`, `*.hpp` | C/C++ |
| `CMakeLists.txt`, `CMakePresets.json`, `CMakeUserPresets.json` | CMake |
| `go.mod`, `go.sum`, `go.work` | Go |
| `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `rust-toolchain` | Rust |
| `composer.json`, `composer.lock`, `*.php` | PHP |
| `Gemfile`, `Gemfile.lock`, `Rakefile`, `*.gemspec`, `.ruby-version` | Ruby |
| `pubspec.yaml`, `pubspec.lock` | Dart |
| `pubspec.yaml` | Flutter |
| `Package.swift`, `*.xcodeproj`, `*.xcworkspace` | Swift |
| `mix.exs`, `mix.lock`, `.formatter.exs` | Elixir |
| `rebar.config`, `rebar.lock`, `*.erl` | Erlang |
| `*.cabal`, `*.hs`, `cabal.project`, `stack.yaml`, `stack.yaml.lock` | Haskell |
| `build.sbt`, `project.scala`, `*.scala` | Scala |
| `deps.edn`, `project.clj` | Clojure |
| `dune-project`, `*.opam`, `.ocamlformat` | OCaml |
| `DESCRIPTION`, `*.Rproj`, `*.R`, `renv.lock`, `.Rprofile` | R |
| `*.rockspec`, `*.lua`, `.luarc.json`, `.luacheckrc` | Lua |
| `build.zig`, `build.zig.zon`, `*.zig` | Zig |
| `Project.toml`, `JuliaProject.toml`, `Manifest.toml`, `*.jl` | Julia |
| `cpanfile`, `cpanfile.snapshot`, `Makefile.PL`, `Build.PL`, `dist.ini`, `*.pl`, `*.pm` | Perl |
| `vite.config.*` | Vite |
| `next.config.*` | Next.js |
| `angular.json` | Angular |
| `vue.config.js`, `*.vue` | Vue |
| `astro.config.*` | Astro |
| `nuxt.config.*`, `.nuxtrc` | Nuxt |
| `svelte.config.*` | SvelteKit |
| `nest-cli.json` | NestJS |
| `artisan` | Laravel |
| `manage.py` | Django |
| `bin/rails` | Rails |
| `symfony.lock`, `bin/console` | Symfony |
| `eas.json`, `app.config.*` | Expo |
| `metro.config.*`, `react-native.config.js` | React Native |
| `capacitor.config.*`, `ionic.config.json` | Ionic / Capacitor |
| `forge.config.*` | Electron |
| `src-tauri/tauri.conf.json` | Tauri |
| `prisma/schema.prisma`, `prisma.config.ts` | Prisma |
| `drizzle.config.*` | Drizzle |
| `.sequelizerc` | Sequelize |
| `alembic.ini` | Alembic |
| `supabase/config.toml` | Supabase |
| `Chart.yaml` | Helm |
| `*.tf`, `*.tofu`, `.terraform.lock.hcl` | Terraform / OpenTofu |
| `ansible.cfg` | Ansible |
| `Pulumi.yaml`, `Pulumi.yml` | Pulumi |
| `Vagrantfile` | Vagrant |
| `*.pkr.hcl`, `*.pkr.json` | Packer |
| `wrangler.toml`, `wrangler.json`, `wrangler.jsonc` | Cloudflare (Wrangler) |
| `vercel.json`, `.vercel` | Vercel |
| `netlify.toml` | Netlify |
| `firebase.json`, `.firebaserc` | Firebase |
| `fly.toml` | Fly.io |
| `railway.json`, `railway.toml` | Railway |
| `render.yaml` | Render |
| `ecosystem.config.js`, `ecosystem.config.cjs`, `ecosystem.config.mjs` | PM2 |
| `Brewfile` | Homebrew |
| `jest.config.*` | Jest |
| `vitest.config.*`, `vitest.workspace.*` | Vitest |
| `playwright.config.*` | Playwright |
| `cypress.config.*`, `cypress.json` | Cypress |
| `pytest.ini`, `conftest.py` | pytest |
| `.mocharc.*` | Mocha |
| `eslint.config.*`, `.eslintrc*` | ESLint |
| `.prettierrc*`, `prettier.config.*` | Prettier |
| `biome.json`, `biome.jsonc` | Biome |
| `.stylelintrc*`, `stylelint.config.*` | Stylelint |
| `ruff.toml`, `.ruff.toml` | Ruff |
| `mypy.ini`, `.mypy.ini` | mypy |
| `.golangci.*` | golangci-lint |
| `rustfmt.toml`, `.rustfmt.toml`, `clippy.toml`, `.clippy.toml` | Clippy and rustfmt |
| `.husky/pre-commit`, `.lintstagedrc*`, `lint-staged.config.*` | husky and lint-staged |
| `ProjectSettings/ProjectVersion.txt` | Unity |
| `project.godot` | Godot |
| `*.uproject` | Unreal Engine |
| `Podfile` | CocoaPods |
| `fastlane/Fastfile` | fastlane |
| `CLAUDE.md`, `.claude` | Claude Code |
| `GEMINI.md` | Gemini CLI |
| `Modelfile` | Ollama |
| `.aider.conf.yml` | aider |
| `.github/copilot-instructions.md` | GitHub Copilot CLI |
| `turbo.json` | Turborepo |
| `nx.json` | Nx |
| `*.sqlite`, `*.sqlite3` | SQLite |
| `*.duckdb` | DuckDB |
| `Dockerfile`, `Containerfile`, `compose.yaml`, `compose.yml`, `docker-compose.yml`, `docker-compose.yaml`, `.dockerignore` | Docker |

Files in subfolders don't count, except `bin/rails`, `bin/console`, `src-tauri/tauri.conf.json`, `prisma/schema.prisma`, `supabase/config.toml`, `.husky/pre-commit`, `ProjectSettings/ProjectVersion.txt`, `fastlane/Fastfile` and `.github/copilot-instructions.md`. An `app.json` alone doesn't select Expo, because React Native projects without Expo use it too. Spring Boot, FastAPI, TypeORM, the PostgreSQL, MySQL, SQL Server, MongoDB and Redis clients, Neon, PlanetScale and Turso, Podman, kubectl, minikube, kind and k3d, WSL, Heroku, Deno Deploy and the AWS, Azure, Google Cloud, DigitalOcean and Oracle Cloud CLIs, SSH, rsync, curl, OpenSSL, GnuPG, the network tools, nginx, systemd, jq, yq, tmux, apt, dnf, winget, Chocolatey, Scoop, ngrok, cloudflared, Stripe CLI, k6, adb, VS Code, Codex CLI and Hugging Face have no signal: a `pom.xml` or a `requirements.txt` doesn't say which framework the project uses, the TypeORM data source can have any name, no project file says which database server or cloud platform the project uses, Kubernetes manifests can have any name, a `Containerfile` already selects Docker, no project file says that WSL is used, a `Procfile` is also used by Dokku and other platforms, Deno Deploy has no file of its own (`deno.json` already selects Deno), and no project file says which cloud CLI is used (`samconfig.toml` belongs to AWS SAM and `azure.yaml` to `azd`), and the server and network tools are used from any project (a `nginx.conf` in the root is usually a template for Docker), the `packages.config` of Chocolatey is the same file NuGet uses, k6 scripts can have any name, and the `AndroidManifest.xml` of an Android app is several folders below the root, almost every project has a `.vscode` folder, and `AGENTS.md` is read by several AI tools, so it selects none. A `pyproject.toml` doesn't select pytest, because it already selects Python and doesn't say which test runner is used. Black has no signal either, because it is configured in `pyproject.toml`. Ansible playbooks and inventories can have any name, so only `ansible.cfg` selects Ansible. A `*.db` file doesn't select SQLite, because many other tools use that extension. A `Makefile` alone doesn't select any category, because projects in many languages use one.

The sections update as you create or delete those files. Turn it off with the `devcommands.detectProject` setting.

## Project scripts

If the `package.json` in the root of a workspace folder has `scripts`, a **Scripts: <folder>** category appears in **In this project**, with one command per script. Each one is written as `npm run <script>`, `pnpm run <script>`, `yarn run <script>` or `bun run <script>`: the extension uses the `packageManager` field of `package.json` and, if it is missing, the lockfile in the root (`pnpm-lock.yaml`, `yarn.lock`, `bun.lock`/`bun.lockb` or `package-lock.json`; `npm` if there is none). The description shows what the script runs.

- Scripts are marked as **caution**, because they run the project's own code. As with any other command, they are written to the terminal without running them.
- They only appear in trusted workspaces, and they update as you edit `package.json` or change the lockfile.
- Only the `package.json` in the root of each folder is read; packages inside a monorepo are not.
- Scripts whose name has spaces or characters other than letters, digits and `: . _ / + -` are skipped and listed in the **DevCommands** output channel.

Turn it off with the `devcommands.projectScripts` setting.

## Custom commands

Add your own categories and commands in your **user** settings, under `devcommands.customCommands`. They appear after the built-in categories and work like any other command: search, favorites, recent, parameters and the destructive-command confirmation. Run **DevCommands: Edit Custom Commands** from the Command Palette to open the setting (it adds an example if it is empty). VS Code completes and checks the fields as you type.

```json
"devcommands.customCommands": [
  {
    "id": "my-project",
    "title": "My project",
    "icon": "rocket",
    "commands": [
      {
        "id": "deploy",
        "title": "Deploy",
        "description": "Deploys to the given environment",
        "command": "pnpm run deploy --env ${env}",
        "params": [{ "name": "env", "label": "Environment", "placeholder": "staging" }],
        "risk": "caution",
        "docs": "https://example.com/deploy-guide"
      }
    ]
  }
]
```

- `id`, `title` and `command` are required; `icon` (a [Codicon](https://microsoft.github.io/vscode-codicons/dist/codicon.html), `terminal` by default), `description`, `params`, `risk` (`safe` by default), `shells`, `tags` and `docs` (an `https://` link to its documentation, which shows the book button) are optional.
- `command` is the bash template; `shells` holds variants for `zsh`, `powershell` or `cmd`. Every `${name}` must be declared in `params`, and templates can't contain line breaks.
- Texts can be a plain string or an object per language, such as `{ "en": "Deploy", "es": "Desplegar" }`.
- They are read only from your user settings (never from a project's `.vscode/settings.json`) and sync across machines with Settings Sync. Invalid entries are skipped; the **DevCommands** output channel says why.

## Languages

The interface follows the VS Code display language and is available in:

English · Español · Português (Brasil) · Français · Deutsch · Italiano · 日本語 · 한국어 · 简体中文 · 繁體中文 · Русский

Any other display language falls back to English. The command catalog (titles, descriptions, parameters and search terms) is also available in all 11 languages; the commands themselves are not translated.

### Improve a translation

Translations were generated and may contain mistakes. Corrections from native speakers are very welcome: [open an issue](https://github.com/D-veloperscallkevin/devcommands-guide/issues) with the language, where the text appears and the wording you suggest.

## Development

The source code of DevCommands Guide is private. Bug reports, ideas and translation fixes are welcome as [issues in the public repository](https://github.com/D-veloperscallkevin/devcommands-guide/issues).

## Support

DevCommands Guide is free. If it saves you time, you can support its development on [GitHub Sponsors](https://github.com/sponsors/D-veloperscallkevin), or with the **Sponsor** button at the top of the DevCommands panel and on the extension page.

## License

DevCommands Guide is free to install and use, for personal or commercial work, but it is not open source: all rights are reserved. The source code is not public, and copying, modifying or redistributing the extension is not allowed. See [LICENSE](LICENSE) for the full terms.

It includes third-party components (React and the VS Code codicons) under their own licenses, listed in [ThirdPartyNotices.txt](ThirdPartyNotices.txt).
