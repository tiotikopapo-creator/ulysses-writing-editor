<div align="center">

# Ulysses Writing Editor: Distraction-Free Long-Form Writing Windows Desktop Client

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://tiotikopapo-creator.github.io/ulysses-writing-editor/)

[![platform](https://img.shields.io/badge/PLATFORM-WIN_11-e11d48?style=flat&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.7%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-ACTIVE-2ea44f?style=flat&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-INSTALLER-f43f5e?style=flat&labelColor=0d1117)]()

</div>

---

Ulysses Writing Editor is a library-based desktop environment Windows that organizes long-form manuscripts into composable sheets, chapters, notes, and research fragments within a single unified project tree. The application pairs a distraction-free editing canvas with a persistent sidebar structural navigation, allowing authors to draft, reorganize, and cross-reference material without leaving the workspace. A built-in export pipeline flattens the assembled library into Word, PDF, or ePub output with consistent styling across every chapter and section. Global search indexes sheet titles, body text, and attachment names, while an attachment vault keeps source documents and clippings bound to the sheets that reference them.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

**Unified sheet library** — stores every chapter, scene, note, and research fragment as an addressable sheet inside a single project tree, so drafting and reference material stay in one place.

- **Distraction-free canvas** — suppresses the sidebar, toolbar, and status bar on demand, leaving only the active sheet visible uninterrupted composition.

- **Markdown-aware styling** — applies headings, emphasis, block quotes, and footnote markers through lightweight markup that survives round-trip import and export.

- **Structured grouping** — aggregates sheets into groups, chapters, and parts, with drag-and-drop reordering and a flattening engine that assembles the tree into one continuous manuscript.

- **Goal and progress tracking** — counts words per sheet, per group, and per session against a configurable daily target, with progress surfaced in the status bar.

- **Direct export pipeline** — renders the assembled project to DOCX, PDF, or ePub with a selectable style set, preserving heading hierarchy, footnotes, and embedded assets.

- **Attachment vault** — keeps images, reference documents, and clipped passages alongside the sheets that cite them, with relative paths that survive library relocation.

- **Global search index** — queries sheet titles, body text, and attachment names from a single field, with incremental reindexing as content changes.

- **Companion command-line helper** — runs headless exports, library queries, and sheet listings from scripts and task schedulers, with per-run overrides format, style, and output path.

- **Configurable editor environment** — exposes typewriter mode, canvas font sizing, autosave interval, and update channel through a documented settings file, with strict validation and clear fallback behavior.

## How It Works

Ulysses Writing Editor is built around a library model in which every piece of written content exists as a discrete, addressable unit. The application window is divided into two persistent regions: the library sidebar, which presents the project hierarchy as an expandable tree, and the editing canvas, which renders exactly one unit at a time in an isolated, chrome-minimized view. The sidebar can be collapsed on demand, leaving only the active text visible on a neutral background with the caret centered sustained drafting sessions.

Content organization follows a three-tier structure. At the leaf level, sheets hold individual chapters, scenes, notes, or research fragments. Sheets are grouped into collections that map to chapters, parts, or thematic clusters, and collections themselves can nest to any depth, allowing a manuscript to mirror its intended table of contents. Each sheet carries its own metadata: word count, modification timestamp, completion status, and an optional synopsis field used to summarize its role within the larger document. Reordering is handled by drag operations in the sidebar, and the resulting order is what the export engine consumes when assembling a final manuscript.

The editor applies structure through lightweight markup rather than opaque formatting state. Headings, emphasis, block quotations, and footnote references are written inline and rendered with live styling, which keeps the underlying text portable and reversible. Research material — images, clipped passages, and reference documents — is attached to the sheets that cite it and stored within the same project container, so a project remains self-contained when moved between machines. A global search index spans sheet titles, body text, and attachment names, returning results ranked by proximity to the active sheet.

Drafting progress is tracked continuously. Word counts are aggregated at the sheet, collection, and project levels, and a configurable daily target drives a session counter displayed in the status bar. A dedicated focus mode suppresses all peripheral interface elements, and a typewriter scrolling option keeps the active line vertically fixed as text advances.

When a project is ready delivery, the export pipeline flattens the collection tree into a single ordered document and applies a selected style set to headings, body text, captions, and footnotes. Output targets include Word, PDF, and ePub, each preserving the structural hierarchy established in the library. The same pipeline is exposed through a command-line companion utility, which performs headless exports and library queries scripted or scheduled workflows, accepting a library path, project name, output format, style set, and destination path as arguments and returning distinct exit codes success, invalid arguments, missing libraries, malformed styles, and write failures.

## Compatibility

Ulysses Writing Editor targets Windows (version 1809, x64) and Windows (22H2 or later) as its primary desktop platform. The build is compiled as a native x64 application and runs without an external runtime dependency; no separate framework installation is required. On systems with 4 GB of RAM the editor operates within a single-sheet working set, while 8 GB or more is recommended projects that keep large attachment vaults indexed. A display resolution of 1280x720 at 100% scaling is the floor; 1920x1080 at 125% scaling is the recommended configuration the distraction-free canvas and pinned sidebar layout.

Storage requirements scale with the library rather than the application. The installer and editor binaries occupy approximately 400 MB, and the library itself, including attachments and the search index, grows with the manuscript. NTFS is the supported file system the library location; placing the library on a secondary SSD indexed by Windows Search preserves global search responsiveness, while network shares are supported read access but not recommended active drafting due to per-sheet lock latency.

The export pipeline is self-contained and does not rely on installed office suites. DOCX output is generated directly, PDF rendering is handled by the bundled renderer, and ePub 3 packaging follows the standard container layout. Style sets are read from the machine-wide `%PROGRAMDATA%\Ulysses\styles\` directory, allowing consistent exports across accounts on the same machine. Markdown and plain-text importers accept UTF-8 and UTF-16 encodings, and the library manager maintains relative attachment paths so a library folder remains portable between machines when copied in full.

The companion `ulysses-cli` helper ships in the same installer and exposes the export and library-inspection capabilities to scripts and task schedulers. It honors the same configuration paths as the desktop application and can operate against a non-default library directory, making it suitable automated nightly exports. The CLI requires no elevation and runs under standard user permissions, matching the desktop editor's access model.

Ulysses Writing Editor is a Windows-only build. The macOS edition, subscription licensing, and cloud sync services are distinct products and are not covered by this compatibility statement. Users should confirm version-specific behavior against the release notes bundled with their installer, as minimum OS versions and renderer capabilities may advance between releases.

## FAQ

### Is Ulysses Writing Editor available at no cost?

Ulysses Writing Editor is distributed as an openly accessible build Windows and. The complete feature set, including the sheet-based library, the distraction-free editor, and the full export pipeline Word, PDF, and ePub, is available without a paid tier or subscription requirement. All bundled components, including the `ulysses-cli` helper, ship in the same installer.

### Can I extend or modify the editor's behavior?

The application exposes several extension points advanced users. Keyboard shortcuts are overridable through `keymap.json`, export styles are defined in editable style sets under `%PROGRAMDATA%\Ulysses\styles\`, and the `ulysses-cli` helper supports scripted automation of exports and library queries. These mechanisms are intended legitimate workflow customization and integration with your own tooling.

### How does the library handle concurrent access from multiple accounts?

The library supports shared NTFS paths with Modify permissions each account. Ulysses acquires a per-sheet lock during writes, so simultaneous edits to distinct sheets proceed safely. Concurrent edits to the same sheet resolve last-writer-wins. heavier multi-author workflows, export the assembled project to DOCX and merge changes in an external editor.

### Does the ePub exporter embed fonts from a custom style set?

Fonts declared in a style set are embedded only when their license explicitly permits embedding. When a font lacks an embeddable license flag, the exporter substitutes a system serif. Inspect the style set's `fonts/` directory and verify each file's license metadata before expecting it to appear in the output.

### How do I relocate a project between machines without breaking attachment links?

Copy the entire library folder rather than individual project subfolders so that relative attachment paths remain intact. If a single project must be moved in isolation, first confirm that no sheets reference attachments outside that project, then link any broken references through the attachment panel after the move completes.

### What happens to the search index after a Windows Search service reset?

A service reset can invalidate the index stored in `%LOCALAPPDATA%\Ulysses\Cache\`. Quit Ulysses entirely, including any tray process, delete the contents of the cache folder without removing the folder itself, and relaunch. The status bar reports indexing progress, and results return once the rebuild finishes.

### Can exports run without the graphical editor open?

Yes. The `ulysses-cli` helper performs headless exports and library queries, which is useful scheduled tasks and build pipelines. Close the editor first so only the CLI holds the library lock, select a format with `-export`, and direct output with `-output`. Exit codes distinguish argument errors, missing libraries, malformed style sets, and write failures.

## Disclaimer

Ulysses Writing Editor is provided as a standalone desktop application Windows and. The build ships with the editing canvas, library manager, export engine Word, PDF, and ePub, Markdown and plain-text importers, the global search index, and the companion command-line helper scripted export and library inspection.

The software is distributed on an "as is" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness a particular purpose, and noninfringement. Authors and maintainers make no guarantee that the editor, export pipeline, or library store will be error-free or uninterrupted in every operating environment.

The application operates entirely on local files. The library, attachment vault, search cache, and configuration files reside in the directories documented in the Configuration section. No user content is transmitted to any external service by the application. Users are responsible maintaining their own backups of the library and attachment vault, particularly before applying updates or migrating between machines.

Export fidelity depends on the source markup, the selected style set, and the capabilities of the target format. Documents containing complex tables, embedded fonts with restrictive licensing, or attachments exceeding practical size thresholds may render differently across DOCX, PDF, and ePub outputs. Verify exported manuscripts against the destination platform before distribution.

The command-line helper executes with the privileges of the invoking user and can read from and write to any library path provided to it. Restrict invocation to trusted scripts and scheduled tasks, and validate arguments before execution. Exit codes are documented in the Command-Line Options section and should be checked programmatically when the helper is used in automation.

Customizations to keymap files, style sets, and configuration JSON are validated strictly. Malformed entries may cause the application to silently ignore the affected file or, in some cases, revert to defaults. Preserve original configuration files before editing.

Ulysses Writing Editor is an independent product and is not affiliated with, endorsed by, or sponsored by any third-party writing platform. Product names referenced in documentation, including Word, PDF, and ePub, are the property of their respective owners and are used solely to describe file format compatibility.

## License

Ulysses Writing Editor is distributed under the MIT License, a permissive, open-source license that grants unrestricted access to the software's source code, binaries, and accompanying documentation. Under the terms of this license, you are permitted to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject only to the conditions outlined below.

The primary condition of the MIT License requires that the original copyright notice and this permission notice be included in all copies or substantial portions of the software. This preserves attribution to the original authors while allowing derivative works to be distributed under different terms if desired. You may incorporate Ulysses Writing Editor into commercial products, internal tooling, or redistributed bundles without royalty obligations.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Contributions submitted to the project are accepted under the same MIT License terms, ensuring that the licensing model remains consistent across the codebase. If you modify the source and distribute the resulting binary, you are encouraged but not required to contribute your changes back to the upstream project. The full license text is included in the LICENSE file at the root of the source distribution.

organizations requiring a formal review, the MIT License is OSI-approved and compatible with the GNU General Public License, allowing combined distribution under GPL terms when the broader work demands it. No separate commercial license, contributor agreement, or attribution clause beyond the copyright notice is required to exercise the rights granted herein.