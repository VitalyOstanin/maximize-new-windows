# 0007 - Declare and verify support for GNOME 45-51

Status: Accepted

Supersedes [0006](0006-support-gnome-45-to-50.md).

## Context

GNOME 51 was released. The extension depends on mutter window APIs, so the new
version must be verified against its source before it is declared.

## Decision

Add `"51"` to `shell-version`. Verified against mutter tags 51.0 and 51.1
(`src/meta/window.h`, `src/meta/meta-enums.h`, `src/core/display.c`,
`src/compositor/meta-window-actor.c`):

- `meta_window_maximize()`, `meta_window_get_maximize_flags()`,
  `meta_window_can_maximize()`, `meta_window_get_frame_rect()` and
  `meta_window_get_window_type()` are unchanged;
- `MetaMaximizeFlags` moved from `window.h` to `meta-enums.h`, which is still a
  public introspected header, so `Meta.MaximizeFlags.BOTH` is still available;
- the `MetaDisplay::window-created` and `MetaWindowActor::first-frame` signals
  are unchanged.

## Consequences

- The capability check from ADR 0002 keeps working unchanged on 51.
- The verification procedure in [CLAUDE.md](../../CLAUDE.md) must be re-run for
  the next GNOME release.
