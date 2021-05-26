## 🔧 Settings
    
### Prerequisites
-   [Configuration File Resolve](https://github.com/neoclide/coc.nvim/wiki/Using-the-configuration-file#configuration-file-resolve)

---

To open the configuration file, use:
```vim
:CocConfig
```

| Config (available options) | Description | Default |
| --- | --- | --- |
| `rpc.id` | Application ID. Change only if you known exactly what you're doing | `768090036633206815` |
| `rpc.enabled` | Controls if the Discord Presence should show across all workspaces | `true` |
| `rpc.ignoreWorkspaces` | List of patterns to match workspace names that should prevent the extension from starting | `[]` |
| `rpc.workspaceElapsedTime` | Controls if the RPC should display elapsed time for a workspace or a single file | `false` |
| `rpc.checkIdle` | Whether or not to check if you are still active or idle and react accordingly | `true` |
| `rpc.idleTimeout` | How long the window should be unfocused (in seconds) to either disable rich presence or display you as idle | `300` |
| `rpc.idleText` | Custom string of the text displaying if you're idle when hovering over the small icon | `Idle` |
| [`rpc.detailsEditing`](#rpcdetailsediting) | Custom string for the details section of the rich presence | `{workspace} {problems}` |
| [`rpc.detailsInExplorer`](#rpcdetailsinexplorer) | Custom string for the details section of the rich presence when browsing the explorer | `Workspace: {workspace}`  |
| [`rpc.detailsIdle`](#rpcdetailsidle) | Custom string for the details section of the rich presence when idling | `Idling` |
| [`rpc.detailsViewing`](#rpcdetailsviewing) | Custom string for the details section of the rich presence when viewing | `In {workspace} {problems}` |
| [`rpc.lowerDetailsEditing`](#rpclowerdetailsediting) | Custom string for the state section of the rich presence | `Working on {filename}:{currentline}:{currentcolumn}` |
| [`rpc.lowerDetailsInExplorer`](#rpclowerdetailsinexplorer) | Custom string for the state section of the rich presence when browsing the explorer | `In explorer` |
| [`rpc.lowerDetailsIdle`](#rpclowerdetailsidle) | Custom string for the state section of the rich presence when idling | `Idling` |
| [`rpc.lowerDetailsViewing`](#rpclowerdetailsviewing) | Custom string for the state section of the rich presence when viewing | `Viewing {filename}` |
| [`rpc.largeImage`](#rpclargeimage) | Custom string for the `largeImageText` section of the rich presence | `Editing a {LANG} file` |
| `rpc.largeImageInExplorer` | Custom string for the `largeImageText` section of the rich presence when browsing the explorer | `In explorer` |
| `rpc.largeImageIdle` | Custom string for the largeImageText section of the rich presence when idling | `Idling` |
| [`rpc.smallImage`](#rpcsmallimage) | Custom string for the smallImageText section of the rich presence | `{appname} v${appversion}` |
| `rpc.showProblems` | Controls if the RPC should show the count of problems (warnings, errors) present in your workspace | `true` |
| [`rpc.problemsText`](#rpcproblemstext) | Custom string of the text displaying the amount of problems in your workspace | `- {count} problems found` |
| [`rpc.workspaceText`](#rpcworkspacetext) | Custom string for the state section of the rich presence when a workspace is found | `{workspace}` |
| [`rpc.lowerDetailsNotFound`](#rpclowerdetailsnotfound) | Custom string for the state section of the rich presence when no workspace is found | `No workspace.` |

### Available Options:

#### **rpc.detailsEditing**
-   `{null}` will be replaced with an empty space
-   `{filename}` will be replaced with the current file name
-   `{workspace}` will be replaced with the current workspace name, if any
-   `{currentcolumn}` will get replaced with the current column of the current line
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number
-   `{problems}` will be replaced with the count of problems (warnings, errors) present in your workspace.

#### **rpc.detailsInExplorer**
-   `{null}` will be replaced with an empty space
-   `{filename}` will be replaced with the current file name
-   `{workspace}` will be replaced with the current workspace name, if any
-   `{currentcolumn}` will get replaced with the current column of the current line
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number
-   `{problems}` will be replaced with the count of problems (warnings, errors) present in your workspace.

#### **rpc.detailsIdle**
-   `{null}` will be replaced with an empty space.

#### **rpc.detailsViewing**
-   `{null}` will be replaced with an empty space
-   `{filename}` will be replaced with the current file name
-   `{workspace}` will be replaced with the current workspace name, if any
-   `{currentcolumn}` will get replaced with the current column of the current line
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number
-   `{problems}` will be replaced with the count of problems (warnings, errors) present in your workspace

#### **rpc.lowerDetailsEditing**
-   `{null}` will be replaced with an empty space
-   `{filename}` will be replaced with the current file name
-   `{workspace}` will be replaced with the current workspace name, if any
-   `{currentcolumn}` will get replaced with the current column of the current line
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number
-   `{problems}` will be replaced with the count of problems (warnings, errors) present in your workspace.

#### **rpc.lowerDetailsInExplorer**
-   `{null}` will be replaced with an empty space
-   `{filename}` will be replaced with the current file name
-   `{workspace}` will be replaced with the current workspace name, if any
-   `{currentcolumn}` will get replaced with the current column of the current line
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number
-   `{problems}` will be replaced with the count of problems (warnings, errors) present in your workspace.

#### **rpc.lowerDetailsIdle**
-   `{null}` will be replaced with an empty space.

#### **rpc.lowerDetailsViewing**
-   `{null}` will be replaced with an empty space
-   `{filename}` will be replaced with the current file name
-   `{workspace}` will be replaced with the current workspace name, if any
-   `{currentcolumn}` will get replaced with the current column of the current line
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number
-   `{problems}` will be replaced with the count of problems (warnings, errors) present in your workspace

#### **rpc.largeImage**
-   `{lang}` will be replaced with the lowercased language ID
-   `{Lang}` will be replaced with the language ID, first letter being uppercase
-   `{LANG}` will be replaced with the uppercased language ID.

#### **rpc.smallImage**
-   `{appname}` will get replaced with NeoVim text.
-   `{appversion}` will be replaced with the installed version of NeoVim.

#### **rpc.problemsText**
-   `{count}` will be replaced by the respective amount of problems.

#### **rpc.workspaceText**
-   `{null}` will be replaced with an empty space
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number

#### **rpc.lowerDetailsNotFound**
-   `{null}` will be replaced with an empty space
-   `{currentline}` will get replaced with the current line number
-   `{totallines}` will get replaced with the total line number