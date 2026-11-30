# DSH media library

Browse, play and tag media in an existing DSH project. Right-click the project and choose **Use as media library**. In Settings, add multiple media folders one at a time, inside or outside the Workspace. Right-click again to open it or remove its designation. Removing a designation retains media files, tags and conversations.

Select a session in a designated project to open its media library next to chat. The video grid scans subdirectories through paged requests, supports filename search, and can be sorted by modification time, name or file size. Select a video for native browser playback; codec support belongs to the browser and no transcoding is provided. Create tag categories and tags, assign multiple tags in the preview, or ask the Agent to append tags. Combine filters across categories and select an active tag again to clear its category filter. Untagged videos appear under Uncategorized.

Workspace owns project identity, title and path. Media folder settings, video indexes, tag categories and tags are stored in `.dsh-media-library/` within the workspace. Previous DSH Home data is retained; existing labels are migrated when a containing media folder is added. Original media is never moved, copied, deleted or edited. No folder is scanned automatically. Directory changes invalidate further paging until refresh. When one folder cannot be read, its existing index is retained, the failure is shown, and other folders continue scanning.

The DSH Web Server authenticates HTTP requests and grants media access to the owner peer. Other principals, absolute paths, traversal, hidden components, Windows alternate streams/devices and descendant symlinks/junctions are refused. Linked descendants are refused even when their target is inside the project. Only supported media types are streamed, excluding HTML and SVG. Single byte ranges support seeking. Windows path checks are not an atomic sandbox against hostile concurrent ancestor replacement; use trusted user project directories.

This release targets the maintenance fork's declared Windows source Web environment. The original standalone OpenList reader and tests remain in source, but this UI connects only local projects and reads no cloud credentials.

Install a fixed Git commit through DSH's synchronizer or official plugin CLI. There are no installation lifecycle scripts or compiled runtime artifacts. Do not replace installed files or use development links. First-load activation follows the official Host lifecycle; project designation and tag edits never require a restart.

Run `npm test` for filesystem, persistence, auth, byte-range and failure regressions; `npm run build` checks runtime JavaScript syntax. Run `npm run test:client -- <current DSH source>` for production React components with synthetic API/controls. This is fixture evidence, not actual-page QA. Release additionally requires an independent DSH Home/port and actual-page checks without copied production credentials or chats.

[中文](README.md)

## License

Original general-purpose plugin code and configuration in this repository are licensed under [MIT](LICENSE). Official DSH, Cua Driver and other external dependencies retain their own copyrights and licenses; this license does not relicense them. `private: true` prevents accidental npm publication and does not declare GitHub repository visibility. Runtime configuration, credentials, sessions and user media are outside this source package.

The Workspace menu always opens the project media panel. Back to chat restores the current conversation. Automatic session media tabs require the optional right Sidebar to be rendered by the active host; the Workspace menu remains available when it is absent.
