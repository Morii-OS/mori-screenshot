# Mori Screenshot

Mori OS has no standalone screenshot application yet. This repository is the reserved destination for one; screen capture today lives inside [Mori Compositor](https://github.com/Morii-OS/mori-compositor).

**Status: intentionally empty. No code has been migrated into this repository.**

## Why it is empty

Mori OS has no standalone screenshot application to migrate. The upstream project
implements screen capture *inside* the compositor, and the migrated copy of that
compositor keeps it there:

| What | Where |
|---|---|
| Capture implementation | `mori-compositor/src/shell/screenshot/` (`screen_capture.cpp`, `capture_overlay.*`, `capture_toolbar.*`, `capture_clipboard.*`, `capture_notifier.*`, `capture_settings.*`) |
| D-Bus interface | name `org.cutefish.Screenshot`, object path `/Screenshot` — published at `src/shell/screenshot/screen_capture.cpp:193`, name requested at `:220` |

Mori repositories were created as one destination per upstream component. Filling a
destination with unrelated code in order to make it look populated was ruled out, so
this repository stays empty until one of the options below is chosen.

## Options, not yet decided

1. **Extract** the capture overlay out of `mori-compositor` into a standalone component
   that still answers on the compositor's D-Bus name. Real work: the overlay is a
   compositor-side surface, not an independent client, so this is a redesign rather than
   a file move.
2. **Repurpose** this repository as a screenshot *client* (region selection UI, annotation,
   clipboard/notification integration) driving the existing D-Bus service.
3. **Retire** the repository. Deleting repositories is out of scope for this migration, so
   this would need an explicit decision and would more likely end as an archived repo
   pointing at `mori-compositor`.

Until then, use the compositor's capture path; nothing here is referenced by
`mori-packaging` and nothing here is expected by any other component.

See `REPOSITORY_MAP.md` in [`mori-os`](https://github.com/Morii-OS/mori-os) for the full
repository-to-upstream mapping and the same note for `mori-documentation`.

## Status and contributing

**Status.** Mori CI does not run here, and no site or package is published: this repository is reserved and holds no code yet.

**Contributing.** [How to send a change](https://github.com/Morii-OS/.github/blob/main/CONTRIBUTING.md) - [build guide](https://github.com/Morii-OS/mori-os/blob/main/docs/building.md) - [where to ask](https://github.com/Morii-OS/.github/blob/main/SUPPORT.md)
