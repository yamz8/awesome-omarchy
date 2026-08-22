# Contribution Guidelines

Thanks for helping keep this list useful.

## What belongs here

This list covers **Omarchy** — the Arch/Hyprland/Quickshell distribution by DHH — and the things built around it. A resource is a good fit when it is:

- **Specific to Omarchy.** Generic Hyprland, Arch or Wayland projects belong in [awesome-hyprland](https://github.com/hyprland-community/awesome-hyprland) unless they were built for Omarchy or integrate with it directly (theme sync, `omarchy` CLI, shell plugin API).
- **Working today.** Plugins and themes should run on the current Omarchy release. Anything abandoned or broken against Quattro will be removed.
- **Documented.** A README that says what it does, how to install it, and what it looks like. Screenshots for anything visual.
- **Open to others.** Public repository, clear license.

Personal dotfiles are only listed when they are documented well enough for someone else to learn from.

## What does not belong

- Forks with no meaningful changes.
- Themes that only rename an existing theme's colors.
- Paid or closed-source tools without a usable free version.
- Anything that ships obfuscated code — shell plugins run unsandboxed inside a long-lived process, so this matters more here than in most ecosystems.

## Adding something

1. Fork the repository and edit `README.md`.
2. Add one entry, in the section where it belongs, in this format:

   ```markdown
   - [Name](https://github.com/owner/repo) - Short description of what it does.
   ```

3. Keep descriptions to one sentence. Start with a capital letter, end with a period, and describe the thing rather than praising it ("Media controls with album art", not "Amazing must-have widget").
4. Do not include star counts, badges or emoji in entries — they go stale.
5. Place new entries where they read best: roughly most useful first within a section, not strictly alphabetical.
6. Open a pull request titled `Add <Name>`, and say in the body what it does and why it earns a spot.

## Adding a new section

Sections need at least three solid entries. Add it to the Contents list too, with an anchor matching the heading.

## Removing something

Pull requests that remove dead links, archived projects or abandoned plugins are as welcome as additions. Say briefly what is broken.

## Self-promotion

Submitting your own project is fine and encouraged. Say that it is yours in the pull request.
