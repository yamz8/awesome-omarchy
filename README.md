# Awesome Omarchy [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/omarchy-logo-dark.svg">
    <img src="assets/omarchy-logo.svg" alt="Omarchy" width="420">
  </picture>
</p>

> A curated list of resources for Omarchy, the beautiful, modern and opinionated Linux distribution by DHH.

Omarchy is an omakase distribution built on [Arch Linux](https://archlinux.org/), the [Hyprland](https://hypr.land/) tiling compositor and the [Quickshell](https://quickshell.org/) desktop toolkit. It installs from its own ISO in a few minutes, encrypts the disk by default, and ships a complete keyboard-driven desktop: a unified menu on `Super + Space`, 22 themes that restyle everything from the terminal to the lock screen, and a full set of developer tools out of the box.

Omarchy 4.0 "Quattro" (August 2026) replaced Waybar, Walker, Mako, SwayOSD, hyprlock and polkit-gnome with a single long-running Quickshell process, `omarchy-shell`, in which the bar, menu, notifications, overlays and lock screen are all **plugins**. That makes the desktop scriptable through the `omarchy` CLI and extensible with third-party plugins installed straight from a Git URL — which is where much of the ecosystem below now lives.

## Contents

- [Official Resources](#official-resources)
- [First-Party Apps and Components](#first-party-apps-and-components)
- [Shell Plugins](#shell-plugins)
  - [Plugin Directories](#plugin-directories)
  - [Bar Widgets and Panels](#bar-widgets-and-panels)
  - [Alternative Bars and Shells](#alternative-bars-and-shells)
- [Themes](#themes)
  - [Theme Galleries](#theme-galleries)
  - [Theming Tools](#theming-tools)
  - [Theme Integrations](#theme-integrations)
  - [Notable Themes](#notable-themes)
- [Applications and Tools](#applications-and-tools)
  - [Desktop Apps](#desktop-apps)
  - [Capture and Dictation](#capture-and-dictation)
  - [Display and Hardware](#display-and-hardware)
  - [Tweaking and Trimming](#tweaking-and-trimming)
  - [AI and Agents](#ai-and-agents)
- [Ports and Derivatives](#ports-and-derivatives)
- [Dotfiles and Rices](#dotfiles-and-rices)
- [Articles](#articles)
- [Videos](#videos)
- [Community](#community)

## Official Resources

- [Omarchy](https://github.com/basecamp/omarchy) - The distribution itself: install scripts, configs, themes, the `omarchy` CLI and the Quickshell desktop.
- [omarchy.org](https://omarchy.org) - Home page and ISO download.
- [The Omarchy Manual](https://omarchy.org/manual/) - Official manual, from first boot to writing your own theme; also shipped in the repo under `manual/`.
- [Releases](https://github.com/basecamp/omarchy/releases) - Release notes for every version, including the 4.0 "Quattro" rewrite.
- [Omarchy ISO](https://github.com/omacom-io/omarchy-iso) - Sources for the installer image.
- [Omarchy Packages](https://github.com/omacom-io/omarchy-pkgs) - Pacman repository from which Omarchy itself is installed and updated.
- [Omarchy Mirror](https://github.com/omacom-io/omarchy-mirror) - Dedicated Arch mirror on Cloudflare R2, with a stable channel that trails upstream by a month.
- [Omarchy Site](https://github.com/omacom-io/omarchy-site) - Source of omarchy.org.

## First-Party Apps and Components

Small programs built by the Omarchy team (`omacom-io`) that ship with or around the distribution.

- [Omawrite](https://github.com/omacom-io/omawrite) - Dead-simple Markdown writing app. No vaults, no plugins, just the words.
- [Omacalc](https://github.com/omacom-io/omacalc) - Floating calculator bound to `Super + Ctrl + Q`.
- [Omacut](https://github.com/omacom-io/omacut) - Minimal video trimmer for cutting a clip to the right length.
- [Herdr](https://github.com/omacom-io/herdr) - Terminal workspace manager with persistent sessions, built as the runtime coding agents live on.
- [Omaterm](https://github.com/omacom-io/omaterm) - Minimal terminal-only omakase for Arch, for servers and headless boxes.
- [Omamac](https://github.com/omacom-io/omamac) - The Omarchy toolchain and defaults, imitated on macOS.
- [ttfx](https://github.com/omacom-io/ttfx) - Terminal text effects as a single static Rust binary, used for Omarchy's animations.
- [Omadots](https://github.com/omacom-io/omadots) - Shared configs across the Omacom family.
- [omarchy-zsh](https://github.com/omacom-io/omarchy-zsh) - Zsh configuration for Omarchy.
- [omarchy-fish](https://github.com/omacom-io/omarchy-fish) - Fish configuration for Omarchy.
- [lumon.nvim](https://github.com/omacom-io/lumon.nvim) - Neovim colorscheme behind the Lumon theme.
- [Omarchy Audio Tuner](https://github.com/omacom-io/omarchy-audio-tuner) - Build DSP tuning profiles for laptop speakers.

## Shell Plugins

Third-party plugins for `omarchy-shell` are plain Git repos with a `manifest.json`, installed with `omarchy plugin add <url>`. They run unsandboxed inside your shell process, so read the source before enabling one.

### Plugin Directories

- [omarchyplugins.com](https://omarchyplugins.com) - The community directory recommended by the manual; browse before you build.
- [Omarchy Plugin Marketplace](https://github.com/HANCORE-linux/omarchy-plugin-marketplace) - Community-curated marketplace with submissions tracked as issues.
- [omarchy-plugins](https://github.com/brianblakely/omarchy-plugins) - Alternative storefront and plugin manager.

### Bar Widgets and Panels

- [Lock Explorer](https://github.com/SirJul1337/omarchy-lock-explorer) - Alternative lock screen designs with a picker to preview and switch between them.
- [Notification Center](https://github.com/Shavanced/omarchy-notification-center-plugin) - Notification history center built on the shell's own notification service.
- [Omarchy Spotify](https://github.com/stappmus/Omarchy-Spotify) - Spotify client in Quickshell rather than Chromium, with themes, a mini player and lyrics.
- [Omamail](https://github.com/huacnlee/omamail) - Mail plugin with Gmail, HEY and IMAP support.
- [omarchy-pods](https://github.com/thisisgm/omarchy-pods) - AirPods in the bar: per-pod battery, listening mode, ANC and ear detection.
- [MPRIS](https://github.com/crmne/omarchy-mpris) - Media controls with album art and playback buttons.
- [Active Window](https://github.com/crmne/omarchy-active-window) - Active-window widget with real app icons and saturation controls.
- [Decent Workspaces](https://github.com/TheTrueFerret/omarchy-decent-workspaces) - Shows only the workspaces in use, on the monitor they belong to.
- [Workspace Name](https://github.com/jankeesvw/omarchy-workspace-name) - Name the current workspace and see the name in the bar.
- [btop Activity](https://github.com/ilyaZar/omarchy-btop-activity) - Live CPU, RAM, GPU and temperature meters with low-overhead btop access.
- [Syncthing](https://github.com/ilyaZar/omarchy-syncthing) - Sync health, folder shortcuts and service control for Syncthing.
- [Screen Time](https://github.com/ax1g/quickshell-screentime-plugin) - Per-app screen time tracker with a donut chart and seven-day trends.
- [Todoist](https://github.com/Aryan-Techie/omarchy-todoist) - Keyboard-first Todoist widget.
- [OmaConnect](https://github.com/jitendradara12/omaconnect) - KDE Connect integration for phone pairing and notifications.
- [Radio Atlas](https://github.com/AksharP5/omarchy-radio-atlas) - Live radio stations explored on a rotatable globe.
- [yt-dlp Queue](https://github.com/AlexZeitler/omarchy-yt-dlp-plugin) - Download queue for yt-dlp with video or audio selection.
- [Cam Stream](https://github.com/tomdavenport/cam-stream) - Movable, low-latency camera window for streaming and recording.
- [Key Visualizer](https://github.com/felixzsh/omarchy-key-visualizer) - Shows the keys you press on screen, for screencasts and pairing.
- [Display Manager](https://github.com/Bmontythe3rd/omarchy-display-manager) - Windows-style multi-monitor management for the Quickshell desktop.
- [Display Scanlines](https://github.com/TyRichards/omarchy-display-scanlines) - Resolution-aware CRT scanline presets in the Display panel.
- [OmaOneDrive](https://github.com/salemsayed/omaonedrive) - OneDrive status, storage and recent sync activity.
- [Mihoro](https://github.com/huacnlee/omarchy-mihoro) - Proxy status and switching from the bar.
- [Mihomo](https://github.com/lijiawei0305-pixel/omarchy-mihomo-plugin) - Status bar plugin for a standalone mihomo core.
- [Omash](https://github.com/ourongxing/omash) - Clash TUI for Quattro, forked from clash-verge-rev without the GUI.
- [Port Forward](https://github.com/omacom-io/omarchy-port-forward-plugin) - Toggle SSH tunnels and bounce a local port between remote hosts.
- [HEY](https://github.com/basecamp/omarchy-hey-plugin) - Email from Basecamp's mail service, in the bar.
- [Basecamp](https://github.com/basecamp/omarchy-basecamp-plugin) - Project notifications and shortcuts in the bar.

### Alternative Bars and Shells

- [Shibumi Shell](https://github.com/HANCORE-linux/Shibumi-Shell) - Native bar and plugin suite for Quattro.
- [Quickshell Rise](https://github.com/HANCORE-linux/quickshell-dots) - Modular Quickshell bar built from scratch for Omarchy.
- [bjarneo/quickshell](https://github.com/bjarneo/quickshell) - Quickshell configs for Omarchy: navbar, omni menu and more.
- [Anomshell](https://github.com/atif-1402/anomshell) - Quickshell configuration for Omarchy.

## Themes

Omarchy ships 22 themes that restyle the desktop, terminal, Neovim, Chromium, btop and the whole shell. Community themes install from a Git URL under *Install > Style > Theme* in the Omarchy menu.

### Theme Galleries

- [Extra Themes](https://omarchy.org/themes/) - The official gallery of community themes, with previews and install URLs.
- [omarchytheme.com](https://omarchytheme.com) - Browse and install community and built-in color schemes.
- [omarchythemes.com](https://omarchythemes.com) - Another comprehensive theme collection with previews.
- [Omarchy Theme Website](https://github.com/limehawk/omarchy-theme-website) - Open-source Next.js theme gallery you can run or contribute to.
- [Wheel-Smith/awesome-omarchy](https://github.com/Wheel-Smith/awesome-omarchy) - Community index of themes with screenshots.

### Theming Tools

- [Aether](https://github.com/bjarneo/aether) - Extracts a cohesive theme from a wallpaper; ships with Omarchy and works standalone elsewhere.
- [Omarchist](https://github.com/tahayvr/omarchist) - GUI theme designer and manager written in Rust.
- [Tēma](https://github.com/bjarneo/tema) - Scriptable theme generator for people who prefer the terminal.
- [Peachy](https://github.com/bjarneo/peachy) - TUI for building terminal color palettes from images.
- [Theme Manager Plus](https://github.com/OldJobobo/theme-manager-plus) - Ratatui alternative to the built-in theme switcher.
- [Omarchy Studio](https://github.com/arino08/omarchy-studio) - One TUI for themes, wallpapers, keybinds, animations and notifications.

### Theme Integrations

- [Omarchy Theme Hook](https://github.com/imbypass/omarchy-theme-hook) - Extends the active Omarchy theme to applications the distro does not style.
- [omarchy-tmux](https://github.com/joaofelipegalvao/omarchy-tmux) - Tmux theme that follows the system theme automatically.
- [Omazed](https://github.com/APS6/omazed) - Live theme switching for the Zed editor.
- [Waybar Themes](https://github.com/HANCORE-linux/waybar-themes) - Omarchy-inspired Waybar themes for any distro, useful if you stayed on Waybar.
- [Minimal Waybar Themes](https://github.com/atif-1402/minimal-waybar-themes) - Minimal Waybar layouts with custom Omarchy modules.

### Notable Themes

- [Lumon](https://github.com/OldJobobo/omarchy-lumon-theme) - Cold corporate palette inspired by *Severance*; now shipped as a built-in.
- [Miasma](https://github.com/OldJobobo/omarchy-miasma-theme) - Muted, earthy, high-contrast scheme.
- [Solitude](https://github.com/HANCORE-linux/omarchy-solitude-theme) - Minimal monochrome theme, also adopted upstream.
- [Last Horizon](https://github.com/HANCORE-linux/omarchy-lasthorizon-theme) - Warm twilight palette, likewise built in since 4.0.
- [Copper Night](https://github.com/hembramnishant50-glitch/omarchy-coppernight-theme) - Tokyo Night derivative in copper and ink.
- [Aetheria](https://github.com/JJDizz1L/aetheria) - Ethereal, soft-contrast theme with matching wallpapers.
- [Aamis](https://github.com/vyrx-dev/omarchy-aamis-theme) - Warm, low-glare dark theme.
- [Void](https://github.com/vyrx-dev/omarchy-void-theme) - Stark near-black theme.
- [Midnight](https://github.com/JaxonWright/omarchy-midnight-theme) - Inky blacks aimed at OLED panels.
- [Ash](https://github.com/bjarneo/omarchy-ash-theme) - Neutral grey scheme.
- [One Dark Pro](https://github.com/sc0ttman/omarchy-one-dark-pro-theme) - The familiar editor palette, system-wide.
- [Dracula](https://github.com/catlee/omarchy-dracula-theme) - The perennial purple-on-charcoal palette.
- [Rose Pine Dark](https://github.com/guilhermetk/omarchy-rose-pine-dark) - Darker take on Rosé Pine.
- [Flexoki Dark](https://github.com/euandeas/omarchy-flexoki-dark-theme) - Ink-on-paper palette tuned for dark rooms.
- [IBM](https://github.com/DimaZbr/omarchy-ibm-theme) - ThinkPad-inspired blues and greys.
- [Koyanagi](https://github.com/YutaKoyanagi10/omarchy-koyanagi-theme) - Sober grayscale minimalism.
- [BlackGold](https://github.com/HANCORE-linux/omarchy-blackgold-theme) - Black and gold with heavy contrast.
- [BlackTurq](https://github.com/HANCORE-linux/omarchy-blackturq-theme) - Black and turquoise variant.
- [Mecha no Onna](https://github.com/HANCORE-linux/omarchy-mechanoonna-theme) - Industrial anime-inspired theme.
- [City 783](https://github.com/OldJobobo/omarchy-city-783-theme) - Cyber-dystopian neon.
- [Event Horizon](https://github.com/OldJobobo/omarchy-event-horizon-theme) - Deep space blues.
- [NES](https://github.com/bjarneo/omarchy-nes-theme) - Eight-bit console nostalgia.
- [Space Monkey](https://github.com/TyRichards/omarchy-space-monkey-theme) - Muted retro-futurist palette.
- [Felix](https://github.com/TyRichards/omarchy-felix-theme) - Minimalist low-saturation theme.
- [Rainy Night](https://github.com/atif-1402/omarchy-rainynight-theme) - Blue-grey rainy mood.

## Applications and Tools

### Desktop Apps

- [Omatunes](https://github.com/Balthazzahr/omatunes) - Local-only offline music player in Rust with MPRIS support.
- [Rencal](https://github.com/t4t5/rencal) - Modern desktop calendar built for Omarchy.
- [Omafiles](https://github.com/Percius04/omafiles) - Keyboard-first, tileable file manager in Qt6.
- [W.O.P.R](https://github.com/28allday/W.O.P.R) - Steam and Gamescope gaming-mode launcher.
- [flutter_omarchy](https://github.com/aloisdeniel/flutter_omarchy) - Build Flutter apps that look and behave like Omarchy natives.

### Capture and Dictation

- [Omasnap](https://github.com/tobi/omasnap) - Native Wayland screenshot and annotation editor for Omarchy and Hyprland.
- [Wayscriber](https://github.com/devmobasa/wayscriber) - Live screen overlay for drawing, annotating, zooming and capturing.
- [hyprwhspr](https://github.com/goodroot/hyprwhspr) - Fast, private, system-wide speech-to-text for Hyprland.
- [ostt](https://github.com/kristoferlund/ostt) - Hotkey voice-to-text for the terminal, pipeable into any tool.
- [Omascribe](https://github.com/jamespember/omascribe) - Dictation helper built around Omarchy's workflow.

### Display and Hardware

- [hyprmon](https://github.com/erans/hyprmon) - TUI monitor configuration with a visual layout and saved profiles.
- [hyprmoncfg](https://github.com/crmne/hyprmoncfg) - Arrange Hyprland monitors without doing coordinate math.
- [hymission](https://github.com/gfhdhytghd/hymission) - Mission-control style workspace and window overview for Hyprland.
- [Arctis Sound Manager](https://github.com/loteran/Arctis-Sound-Manager) - GUI for SteelSeries Arctis headsets, EQ and chat mix included.

### Tweaking and Trimming

- [Omarchy Cleaner](https://github.com/maxart/omarchy-cleaner) - Remove pre-installed apps and web apps you do not want.
- [À la carchy](https://github.com/DanielCoffey1/a-la-carchy) - Fast debloater for trimming an install down to essentials.
- [Omarchy Supplement](https://github.com/typecraft-dev/omarchy-supplement) - Extra packages, dotfiles and overrides to apply after installing.
- [hyprconf2lua](https://github.com/Prateek-squadron/hyprconf2lua) - Convert Hyprland `.conf` files to Lua for newer Hyprland releases.

### AI and Agents

- [claudebar](https://github.com/mryll/claudebar) - Claude Code usage limits, spending and pacing in the bar.
- [Agent Bar](https://github.com/othavi0/omarchy-agent-bar) - AI quota with usage windows and reset countdowns.
- [ai-usagebar](https://github.com/akitaonrails/ai-usagebar) - Rust widget tracking Claude, GPT, GLM and OpenRouter plans and credits.

## Ports and Derivatives

- [omarchy-nix](https://github.com/henrysipp/omarchy-nix) - The Omarchy setup ported to NixOS as a flake and modules.
- [Omanix](https://github.com/T00fy/omanix) - Another NixOS module inspired by Omarchy.
- [omarchy-mac](https://github.com/omarchy-mac/omarchy-mac) - Omarchy on Apple Silicon, on top of Asahi Arch.
- [omarchy-mac guide](https://codeberg.org/malik-na/omarchy-mac) - The user-driven M1/M2 guide referenced by the manual.
- [omarchy-on-cachyos](https://github.com/mroboff/omarchy-on-cachyos) - Install Omarchy on top of an existing CachyOS system.
- [omarchy-cachyos](https://github.com/lentra0/omarchy-cachyos) - Opinionated CachyOS and Hyprland setup in the same spirit.
- [Omadora](https://github.com/elpritchos/omadora) - Minimal Fedora Hyprland install based on Omarchy.
- [Okimarchy](https://github.com/cristian-fleischer/okimarchy) - Omarchy with the Niri scrollable compositor instead of Hyprland.
- [Deckarchy](https://github.com/aorumbayev/deckarchy) - Fixes the Steam Deck OLED hardware quirks after putting Omarchy on one.
- [ArchRiot](https://github.com/CyphrRiot/ArchRiot) - Curated Arch experience heavily influenced by Omarchy.
- [Omacosy](https://github.com/paulsp94/omacosy) - Omarchy-style tiling desktop for macOS, written in Swift.

## Dotfiles and Rices

- [j5onrf/dots](https://github.com/j5onrf/dots) - Minimal Hyprland and Quickshell rice with local AI integrations.
- [sspaeti/dotfiles](https://github.com/sspaeti/dotfiles) - Neovim, zsh, tmux and Obsidian configs from a long-time Omarchy user.

## Articles

- [Omarchy is out](https://world.hey.com/dhh/omarchy-is-out-4666dd31) - DHH announces the project and explains the omakase premise.
- [Omarchy 2.0](https://world.hey.com/dhh/omarchy-2-0-16fefc15) - The release that turned a config into a distribution.
- [All-in on Omarchy at 37signals](https://world.hey.com/dhh/all-in-on-omarchy-at-37signals-68162450) - Moving a company's Ops and Ruby teams onto it over three years.
- [Omarchy micro-forks Chromium](https://world.hey.com/dhh/omarchy-micro-forks-chromium-1287486d) - Why live theming needed a patched browser.
- [A petabyte worth of Omarchy in a month](https://world.hey.com/dhh/a-petabyte-worth-of-omarchy-in-a-month-a1fc538e) - Adoption numbers from the ISO mirror.
- [Omarchy 4.0 released](https://www.phoronix.com/news/Omarchy-4.0-Released) - Phoronix on the Quickshell rewrite.
- [Omarchy 4.0 "Quattro" is here](https://linuxiac.com/arch-based-omarchy-4-0-quattro-is-here-with-its-biggest-desktop-overhaul-yet/) - Linuxiac's walkthrough of the biggest desktop overhaul yet.
- [Omarchy: an opinionated Arch/Hyprland setup](https://www.ssp.sh/brain/omarchy/) - Working notes from someone using it daily.
- [Install Omarchy](https://computingforgeeks.com/install-omarchy-arch-hyprland-linux/) - Step-by-step install walkthrough with screenshots.

## Videos

- [DHH discusses Linux and Omarchy](https://www.youtube.com/watch?v=zikJTpJgzzo) - The long-form pitch, in DHH's own words.
- [Omarchy for Newbs](https://www.youtube.com/watch?v=6YJImMYKefk) - Typecraft's introduction for people new to tiling window managers.
- [You installed Omarchy, now what?](https://www.youtube.com/watch?v=d23jFJmcaMI) - What to do after first boot.
- [Omarchy 4: what's new](https://www.youtube.com/watch?v=LB1K5j38t6Y) - Tour of the Quattro shell while it was in alpha.

## Community

- [Discord](https://omarchy.org/discord) - The main community, including *#omarchy-help* and *#omarchy-on-other*.
- [GitHub Discussions](https://github.com/basecamp/omarchy/discussions) - Hardware reports, VM guides and questions.
- [Issues](https://github.com/basecamp/omarchy/issues) - Bug reports and feature requests.
- [DHH on X](https://x.com/dhh) - Release notes, demos and arguments about all of it.

## Related Lists

- [aorumbayev/awesome-omarchy](https://github.com/aorumbayev/awesome-omarchy) - The original Omarchy list, with a large theme index.
- [awesome-hyprland](https://github.com/hyprland-community/awesome-hyprland) - Everything for the compositor underneath.
- [awesome-herdr](https://github.com/yigitkonur/awesome-herdr) - Tools and workflows for Herdr, the agent runtime Omarchy ships.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

*The Omarchy wordmark above belongs to the Omarchy project and is used here to identify it. This list is released under [CC0-1.0](LICENSE).*
