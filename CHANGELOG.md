# Changelog

## 0.1.10 (2026-12-29)

- 扩展兼容范围，新增 DSH 0.4.1-alpha.1。
- Add DSH 0.4.1-alpha.1 to the supported version ranges.

## 0.1.9 (2026-12-26)

- 兼容目标：DSH 0.4.0-rc.1。保留已有版本范围，验证待完成。
- Compatibility target: DSH 0.4.0-rc.1. Existing version ranges remain; validation is pending.

## 0.1.8 (2026-12-26)

- 安装清单增加对 DSH 0.4.0-alpha.2 的支持，原有版本范围保持不变。
- The manifest adds support for DSH 0.4.0-alpha.2 and retains the previous version ranges.

## 0.1.7 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1. Previous version ranges remain in the manifest.

## 0.1.6

- Support the DSH 0.3.0-rc.2 Windows source Web host and its tools and client primitives.

## 0.1.5

- Use the current DSH Web Server for authenticated media requests. Writes require an owner and match both the origin protocol and authority.

## 0.1.4

- Show a recursive video grid next to sessions in designated workspaces, with category filters and multiple tags per video.
- Let users create tag categories and let Agents append labels without replacing existing tags.
- Sort videos by modification time, name, or file size.
- Choose media folders inside or outside the workspace and keep the library settings and tags in the workspace.
- Display video-frame covers and manage folders and tag categories in settings.
- Keep other folders available when one media folder cannot be scanned, retaining its previous index.
- Preserve Agent labels added while a user is editing a video's tags.
- Combine filters across tag categories when browsing videos.
- Make multiple media folders easier to manage and add filename search to the video grid.
- Show loading while the session media-library membership is being checked.

## 0.1.3

- Restore the required `id` for the session-header list slot; `key` is reserved for keyed slots. Retain project-menu navigation through the main panel.

## 0.1.2

- Open Workspace media actions in the project panel even when a Session is mounted without a visible right Sidebar. Register the session-header contribution with the public slot key.

## 0.1.1

- License the original plugin code and configuration under MIT, include the license in package files, and retain the npm private marker. External dependencies keep their own licenses.

## 0.1.0

- Designate existing Workspace projects through their context menu and open a project media panel without entering another path.
- Browse bounded directory pages, play media through authenticated byte-range reads, and persist tags separately from original files.
- Preserve project conversations, media and labels when removing a designation; clean up streams and UI registrations on unload.
- Keep filesystem boundaries, owner authentication, persistence failures and directory changes covered by focused regressions.
