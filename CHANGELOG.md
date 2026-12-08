# Changelog

## 1.4.1

- **Fixed:** going straight from one dashboard view with a camera card to another view with a camera card could leave the camera that was showing on the first view frozen on the second, while the other cameras showed "Connecting…" and loaded normally. Both cards requested the identical stream URL, so the browser reused the old connection's last frame instead of opening a new stream. Each card now adds a private marker to its stream URLs every time it becomes active, so it always gets its own live connection. Switching cameras within a card is still instant

## 1.4.0

- **Fixed:** on narrow cards the "Now" label on the timeline bar overlapped the first hour label. Labels that would touch the previous one are now hidden
- **Fixed:** switching camera sometimes showed "Connecting…" for a few seconds in `thumb_mode: stream`. Home Assistant rotates camera access tokens every few minutes, so the main image's freshly built stream URL no longer matched the tile that was already streaming that camera, and the browser opened a brand new stream. The main image now reuses the tile's own stream URL, so the browser shares the connection it already has and the switch is instant. It only reuses a tile showing the same camera entity, so SD tiles (`camera.x_low`) never replace an HD main image
- **New:** when a camera is picked, the main image shows that tile's current frame straight away (instead of a "Connecting…" message) until the new stream delivers its first frame. This also covers cases where the tile can't be reused, such as SD tiles with an HD main image
- **New:** the new main stream goes first: background loading of recordings, snapshot refreshes and thumbnail preloading wait until it has a frame (or 8 seconds), so they can't queue ahead of it. Live tiles are never paused
- **Changed:** the HD/SD badge moved from the bottom right to the left of the fullscreen button at the top right of the main image, so it no longer covers the camera's own date stamp or the Motion indicator at the top left

## 1.3.0

- **New:** `orientation: horizontal` puts the camera tiles to the right of the main image, timeline bar and recording strip. Cards narrower than 600 px still stack the tiles below. Available in the visual editor as **Arrangement**
- **New:** frozen live images are detected and reconnected automatically (`auto_reconnect`, on by default). A picture that hasn't changed for 15 seconds, or never appeared, gets a fresh connection, with a growing wait so a still scene isn't reconnected forever. The card also reconnects when restored from the back/forward cache
- **Changed:** visual editor options reworded and reordered: **Show recording strip**, **Show timeline bar**, **Show timeline tab** and **Load camera recordings in the background** now sit together in that order, followed by **Reconnect frozen live images automatically**
- **Docs:** the README now installs the card from the Home Assistant Marketplace, with an **Open in your Home Assistant** button, and no longer describes the HACS custom-repository steps

## 1.2.1

- **New:** per-camera options can now be set in the visual editor. A **Camera options** section has a collapsible panel for each camera with its display name, low-res camera and motion sensor (`name`, `low_entity`, `motion_entity`), so these no longer need YAML. Blank fields use the defaults
- **Fixed:** the editor label for the timeline bar said it sits under the strip

## 1.2.0

- **New:** a compact 24-hour timeline bar above the recordings strip, in the style of a CCTV player. It always shows the last 24 hours with the current time at the far left. Light green blocks show when recordings exist, indigo ticks are videos, dark navy ticks are snapshots, and a pink cursor marks the recording you last opened
- An outlined box on the bar shows which clips are visible in the strip below and moves as the strip is scrolled
- Tap the bar to open the nearest recording; hovering with a mouse shows the time
- Green (`#6a994e`) background with no border and sharp, pixel-aligned markers. All colours can be overridden with `--me-bar-*` CSS variables
- Follows `strip_content`, loads quietly in the background for every camera (skipped on SD) and slides along with the clock. Turn it off with `timeline_bar: false`
- **Fixed:** the card no longer throws if the browser attaches it before its configuration arrives

## 1.1.0

- **New:** `select_on_motion` makes a camera the main camera when it starts detecting motion, with `select_on_motion_lock` to leave your own choice alone for a while
- **Changed:** grid tiles now follow the HD/SD button, so switching to SD changes the tiles as well as the main image. This replaces `thumb_low_res` with `thumb_quality` (`follow`, `low` or `normal`); an existing `thumb_low_res` setting is ignored
- **New:** the recordings strip shows same-size placeholder tiles from the first draw (and keeps its height in empty and error states), so it no longer looks blank or jumps in size while loading
- **New:** `strip_prefetch` loads every camera's strip and its first thumbnails in the background, so switching camera is instant. Strips refresh quietly without blanking, and thumbnails aren't preloaded on SD
- **Fixed:** a thin black bar along the top of video clips in the strip and timeline. Thumbnails close to the tile's shape now fill it edge to edge; very different ones (such as a generic placeholder picture) are still shown whole
- **Fixed:** a thin black border around the live image and grid tiles. The selection and motion highlights are now drawn as an outline, so nothing shows around a tile that isn't highlighted
- **Fixed:** recording clips whose thumbnail was a generic placeholder were shown at a different size and broke the strip and timeline layout. All clips are now the same size

## 1.0.0

Initial release.

- Live MJPEG main view with a tile grid (tap to promote) or single layout with camera chips
- SD / HD / Auto quality, using Home Assistant `proxy` cameras for SD
- Motion indication from the `motioneye.motion_detected` event and optional binary sensors
- Recordings strip under the main image (videos, snapshots or both)
- Timeline tab of motionEye videos and snapshots grouped by day, with an in-card player
- Per-day loading with `timeline_days` and `timeline_limit`, and a load summary line
- Images keep each camera's real aspect ratio
- Visual editor, including a generator for the low-resolution proxy camera YAML
- HACS support
