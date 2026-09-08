# GrobTree Toolbar Buttons

GrobTree exposes two stacked toolbars inside the IntelliJ tool window. The **primary toolbar** (top strip) hosts quick-start actions, and the **main toolbar** carries the controls you use while exploring logs. Every button is listed below with its IntelliJ icon (served from [intellij-icons.jetbrains.design](https://intellij-icons.jetbrains.design)) and a short description of what it does.

## Primary Toolbar (No Tab Open)

| Icon | Purpose |
| --- | --- |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/runAll.svg" width="20" alt="RunAll"> | Scan every open project for running configurations, open GrobTree tabs for them, and start evaluating their live output. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/openNewTab.svg" width="20" alt="OpenNewTab"> | Create an empty GrobTree tab so you can import or attach logs manually. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/general/information.svg" width="20" alt="Information"> | Show the “About GrobTree” panel with version details, links, and diagnostics. |

## Main Toolbar (Log Exploration)

| Icon | Purpose |
| --- | --- |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/toolbarDecorator/import.svg" width="20" alt="Import"> | Open the import dialog to load logs from disk, clipboard, or a custom provider. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/annotate.svg" width="20" alt="Annotate"> / <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/menu-paste.svg" width="20" alt="MenuPaste"> | Re-run the last import with the previously chosen source and options. The document icon indicates file-based imports; the clipboard icon appears when the last import used clipboard data. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/debugger/attachToProcess.svg" width="20" alt="Attach"> / <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/restartDebugger.svg" width="20" alt="RestartDebugger"> | Attach the current tab to a chosen IntelliJ run configuration and stream its output live. Once attached, the icon changes to a detach indicator (restart debugger) so you can disconnect quickly. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/expui/fileTypes/addAny.svg" width="20" alt="AddAny"> / <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/fileTypes/any_type.svg" width="20" alt="AnyType"> | Tail an external file and push new lines directly into the active GrobTree tab. While a file is attached, the icon turns into the filled document so you know the tailer is active. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/debugger/threadRunning.svg" width="20" alt="ThreadRunning"> / <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/debugger/threadFrozen.svg" width="20" alt="ThreadFrozen"> | Toggle automatic evaluation for newly started run configurations (live attach on/off). The icon flips to the pause glyph when GrobTree is currently following a live process. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/menu-saveall.svg" width="20" alt="MenuSaveAll"> | Persist the buffer of the current tree (including processed entries) to a file. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/general/layoutEditorOnly.svg" width="20" alt="LayoutEditorOnly"> | Open the buffered tree content in a regular editor tab for diffing or inspection. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/refresh.svg" width="20" alt="Refresh"> | Rebuild the tree from a previously saved buffer (useful after reloading a configuration). |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/gc.svg" width="20" alt="GC"> | Split button that exposes clearing commands. Default click clears the active tree. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/expandall.svg" width="20" alt="ExpandAll"> | Expand every node in the current tree. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/collapseall.svg" width="20" alt="CollapseAll"> | Collapse the entire tree to top-level nodes. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/previousOccurence.svg" width="20" alt="Previous"> | Jump to the previous corresponding node (paired requests/responses, etc.). |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/nextOccurence.svg" width="20" alt="Next"> | Jump to the next corresponding node. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/find.svg" width="20" alt="Find"> / <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/findEntireFile.svg" width="20" alt="FindEntireFile"> | Open the search box scoped to the current GrobTree tab. When search is already active, the icon shows the filled magnifier. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/show.svg" width="20" alt="Show"> / <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/toggleVisibility.svg" width="20" alt="ToggleVisibility"> | Remove active filters so every processed entry is displayed again. While “show all” is enabled, the icon changes to the reveal eye. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/general/projectTab.svg" width="20" alt="ProjectTab"> | Split button for opening the raw output tab. Offers XML, JSON, and plain text variants. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/highlighting.svg" width="20" alt="Highlighting"> | Rename the current GrobTree tab. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/openNewTab.svg" width="20" alt="OpenNewTab"> | Quickly create a new tab from the main toolbar. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/expui/general/settings.svg" width="20" alt="Settings"> | Edit tab-specific settings such as regex selection, display options, and listeners. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/general/information.svg" width="20" alt="Information"> | Open the information dialog for the active tab (see detailed breakdown below). |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/ide/notification/ideUpdate.svg" width="20" alt="IdeUpdate"> / <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/ide/notification/pluginUpdate.svg" width="20" alt="PluginUpdate"> | Reapply the configuration defaults to the current tab when GrobTree detects changes. If nothing needs updating, the icon reverts to the greyed plugin badge. |

### Clear Tree Split Button

| Icon | Purpose |
| --- | --- |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/gc.svg" width="20" alt="GC"> | Remove all entries from the active tree while keeping attachments intact. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/debugger/attachToProcess.svg" width="20" alt="AttachToProcess"> | Clear every tree that is currently attached to a running process. |

### Show Output Split Button

| Icon | Purpose |
| --- | --- |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/general/projectTab.svg" width="20" alt="ProjectTab"> | Open the original raw output in a side tab without changing its formatting. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/expui/fileTypes/xml.svg" width="20" alt="XML"> | Render the raw output with XML syntax highlighting. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/expui/fileTypes/json.svg" width="20" alt="JSON"> | Render the raw output with JSON syntax highlighting. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/expui/fileTypes/text.svg" width="20" alt="Text"> | Render the raw output as plain text (no syntax highlighting). |

### Find Toolbar (Inside the Search Strip)

| Icon | Purpose |
| --- | --- |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/search.svg" width="20" alt="Search"> | Focus the search field and apply the query to the current tree. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/matchCase.svg" width="20" alt="MatchCase"> | Toggle case-sensitive search. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/previousOccurence.svg" width="20" alt="PreviousOccurence"> | Move to the previous search match. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/nextOccurence.svg" width="20" alt="NextOccurence"> | Move to the next search match. |

### Tree Context Menu Highlights

These actions live in the tree context menu but are worth knowing when documenting buttons that appear with icons elsewhere.

| Icon | Purpose |
| --- | --- |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/copy.svg" width="20" alt="Copy"> | Copy the selected node’s caption or value to the clipboard. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/menu-saveall.svg" width="20" alt="MenuSaveAll"> | Save the value of the selected node to disk. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/copy.svg" width="20" alt="Copy"> | **Create CURL Command**: for replayable Apache CXF request nodes, generate a `curl` command and copy it to the clipboard. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/runAll.svg" width="20" alt="RunAll"> | **Replay In HTTP Client**: for replayable Apache CXF request nodes, open a generated `GrobTree-Replay.http` request in IntelliJ HTTP Client. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/collapseall.svg" width="20" alt="CollapseAll"> | Collapse the selected set of top-level nodes into a synthetic group. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/diff.svg" width="20" alt="Diff"> | Compare nodes inside the current tab, project, or across projects. |

See [Replay Apache CXF Requests](../cxf-request-replay.md) for a step-by-step walkthrough and troubleshooting.

## Info Dialog (Per-Tab)

Press the main-toolbar info button to open a compact menu with diagnostics and shortcuts:

| Icon | Entry | Purpose |
| --- | --- | --- |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/fileTypes/config.svg" width="20" alt="Config"> | **Open Tab Log** * | Opens a read-only “Configuration loading” document showing everything GrobTree recorded while loading the current configuration—helpful for spotting parse warnings or errors without rerunning anything. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/general/settings.svg" width="20" alt="Settings"> | **Open Plugin Settings** | Jumps straight to `Settings → Tools → GrobTree`, where you can switch configuration sources, reload files, or adjust advanced behaviour. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/nodes/resourceBundle.svg" width="20" alt="ResourceBundle"> | **Built-In Resources ▸ Icons** † | Shows all IntelliJ icons GrobTree can reference, with copyable names for use in captions or ConverterConfig files. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/actions/colors.svg" width="20" alt="Colors"> | **Built-In Resources ▸ Colors** † | Lists available JBColor names. |
| <img src="https://intellij-icons.jetbrains.design/icons/AllIcons/general/showInfos.svg" width="20" alt="ShowInfos"> | **About GrobTree** | Displays the installed plugin version, author, and branding so you can confirm which build you’re testing or reporting on. |

\* The tab log entry is shown only when a GrobTree tab is active; global shortcuts remain available even when no tab is selected.  
† Both entries live inside the **Built-In Resources** submenu; pick the variant you need from the fly-out list.

Use the listed names in `ConverterConfig.xml` with the `JB.` prefix (for example `JB.AllIcons.General.BalloonError`), or as colours via `JB.JBColor.*` and `FC.*`. Details: [Icons and Colors](../converter-config.md#icons-and-colors).
