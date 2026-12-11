# AGENTS.md

This project conforms to Bevry's skills.
Reference their remote URLs only — do not pull their contents into this file.
When a referenced skill applies with this project's tweaks, the local `<name>.md` file at this repo root references the remote URL and lists the tweaks underneath;
this process is documented in the upstream repo's [local tweaks pattern](https://github.com/bevry-vibes/skills#local-tweaks-pattern).

- https://github.com/bevry-vibes/skills/blob/main/policy.md — **applies.** Bevry's AI policy, mandating which AIs are permitted
- https://github.com/bevry-vibes/skills/blob/main/secrets.md — **applies.** Secrets come only from their documented locations; never probe for them, print them, or commit them
- https://github.com/bevry-vibes/skills/blob/main/author.md — **applies.** Authorship: identities, the co-author and assisted-by trailers, and signing — human commits sign through 1Password, agent-made commits are never signed
- https://github.com/bevry-vibes/skills/blob/main/commits.md — **applies.** Commit hygiene and the release flow: version bump, draft the notes, the annotated `<version>` tag carries them, and the workflow publishes the release with the tag's message as the body
- https://github.com/bevry-vibes/skills/blob/main/conventions.md — **applies.** The bevry/base config files, the wrapping rule (break for meaning, never for width), and splat naming
- https://github.com/bevry-vibes/skills/blob/main/plans.md — **applies.** Cross-harness plan recording in `.plans/`
- https://github.com/bevry-vibes/skills/blob/main/build.md — **applies.** Menu-bar/tray build, packaging, and login-autostart; this repo is the native-Rust worked example (`src/system.rs`)
- https://github.com/bevry-vibes/skills/blob/main/automate.md — **applies.** Never grant a terminal or harness. This repo is the Input Monitoring worked example: a stable signing identity, Aural.app, and self-disclaim for the bare CLI.
- https://github.com/bevry-vibes/skills/blob/main/minimax.md — **applies** when the running agent is a MiniMax M3 model (its rules gate themselves on model and harness)

## project rules

- Use `macos-tcc` for TCC preflight, request, and reset. Do not add direct TCC FFI or duplicate the protected-path probe.
- Pin Rust to the latest stable version in `rust-toolchain.toml` and CI.
