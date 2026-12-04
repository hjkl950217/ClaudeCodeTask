# cct — Claude Code Task

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)](https://github.com/hjkl950217/ClaudeCodeTask)
[![PowerShell 7.6+](https://img.shields.io/badge/PowerShell-7.6%2B-5391FE?logo=powershell&logoColor=white)](https://github.com/PowerShell/PowerShell)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-12-239120?logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![Pester 6](https://img.shields.io/badge/tested%20with-Pester%206-brightgreen)](https://pester.dev)
[![GitHub stars](https://img.shields.io/github/stars/hjkl950217/ClaudeCodeTask?style=social)](https://github.com/hjkl950217/ClaudeCodeTask)
[![GitHub top language](https://img.shields.io/github/languages/top/hjkl950217/ClaudeCodeTask)](https://github.com/hjkl950217/ClaudeCodeTask)
[![PSGallery](https://img.shields.io/powershellgallery/v/ClaudeCodeTask?label=PSGallery&logo=powershell&logoColor=white)](https://www.powershellgallery.com/packages/ClaudeCodeTask)

Claude Code 任务文件夹选择器：一条命令列出所有 [Claude Code](https://claude.ai/code) 任务文件夹/会话，选中自动 `cd` 并启动 `claude`。

*Claude Code task folder selector: one command lists all Claude Code task folders/sessions; select one to `cd` into it and launch `claude`.*

> 主要测试平台：Windows（Windows 11 / PowerShell 7.6）。其他平台理论上可运行，但未系统验证。

> *Primary test platform: Windows (Windows 11 / PowerShell 7.6). Other platforms should work in theory but are not systematically verified.*

## 效果预览

*Preview*

![交互式模式截图（Interactive mode）](image/interactive-mode.png)

![命令式模式截图（Command mode）](image/command-mode.png)

## 功能

*Features*

- 全屏卡片网格选择器，键盘导航、实时搜索过滤

  *Full-screen card-grid selector with keyboard navigation and real-time search filtering.*
- 命名会话即目录入口：起过名字的会话不受消息条数限制，同名多段（`/clear` 派生）合并成一张卡

  *A named session becomes the entry point for its directory: named sessions bypass the message-count threshold, and segments sharing a name (from `/clear`) merge into one card.*
- 按项目根归组：从会话启动目录向上找最近的含 `CLAUDE.md` 或 `AGENTS.md` 的目录，同一条会话链（`claude -c`／`--resume` 续接产生的祖先与后代文件）不再被拆成两张卡

  *Groups by project root: the nearest ancestor of the session start directory containing `CLAUDE.md` or `AGENTS.md`, so one session chain (ancestor and descendant files produced by `claude -c` / `--resume`) no longer splits into two cards.*
- 命令式模式：`cct list` / `find` / `run` 直接输出或启动，支持 `--json` 与按会话 ID 精确恢复，便于脚本调用

  *Command mode: `cct list` / `find` / `run` print or launch directly, with `--json` output and resume-by-session-ID for scripting.*
- 选中卡片后在会话的启动目录执行启动命令，退出 claude 后终端留在该目录

  *Selecting a card runs the launch command in the session's start directory; the terminal stays there after claude exits.*
- 增量缓存：热启动扫描加速约 65-73%

  *Incremental cache: warm-start scanning is about 65-73% faster.*
- `cct clear` 清理：无参清 cct 扫描缓存（下次扫描全量重建）；`-cc` 按行数判定清理多余 Claude Code 会话（每目录保留最新 ≥ 阈值会话，先预览过滤规则与待删清单，确认后删除）

  *`cct clear` cleanup: a bare call clears the cct scan cache (fully rebuilt on the next scan); `-cc` removes surplus Claude Code sessions by line-count threshold (keeps the newest ones ≥ threshold per folder, previews the filter rules and the delete list, then deletes after confirmation).*
- `cct update` 自动更新：查 PowerShell Gallery 最新版并直接安装，已是最新版则直接告知

  *`cct update` self-update: checks the latest version on the PowerShell Gallery and installs it, or reports that you are already up to date.*

## 技术亮点

*Tech highlights*

- **预编译 C# 内核（ClaudeCodeTask.Core）**：性能关键路径由 C# 内核 dll 承担（`CctScannerV6` 并行读盘扫描），PowerShell 只做类型转换与缓存调度，扫描提速约 24 倍

  *Pre-compiled C# kernel (ClaudeCodeTask.Core): performance-critical paths run in the C# dll (`CctScannerV6` parallel disk scan), while PowerShell only does type conversion and cache scheduling — about 24x faster scanning.*
- **并行扫描**：C# `Parallel.For` 并发读盘，无共享状态，单文件异常不中断整体

  *Parallel scan: C# `Parallel.For` reads the disk concurrently with no shared state; a single file error never aborts the whole run.*
- **增量缓存**：文件数 ≥ 20 且缓存存在时，按 mtime+size 复用精确结果，热启动快约 65-73%

  *Incremental cache: with at least 20 files and an existing cache, exact results are reused by mtime+size — about 65-73% faster warm start.*
- **纯 .NET 目录判定**：`Directory.Exists` 替代 `Test-Path`，免 PowerShell 提供程序开销

  *Pure .NET directory checks: `Directory.Exists` instead of `Test-Path` avoids PowerShell provider overhead.*
- **行 diff 重绘**：选择器仅重绘变化行，覆盖式写入；仅当新行变短或整行被删时清尾，无闪烁

  *Line-diff redraw: the selector only redraws changed lines with overwrite writes, clearing the tail only when a line gets shorter or is removed — flicker-free.*

## 安装

*Installation*

### 前置条件

*Prerequisites*

- [PowerShell 7.6+](https://github.com/PowerShell/PowerShell)
- [Claude Code](https://claude.ai/code)
- [Pester 6](https://pester.dev)（仅开发测试需要，Required for development testing only.）

### 方式一：从 PowerShell Gallery 安装（推荐）

*Option 1: install from the PowerShell Gallery (recommended)*

```powershell
# 安装模块（命令为 cct）
# Install the module (the command is cct)
Install-Module -Name ClaudeCodeTask -Scope CurrentUser
```

- 安装后命令为 **`cct`**（模块名 `ClaudeCodeTask`、命令 `cct`），重开终端即可使用

  *The command is **`cct`** (module `ClaudeCodeTask`, command `cct`); reopen the terminal to use it.*
- **无需手动导入**：PowerShell 会在你首次输入 `cct` 时自动从 `$env:PSModulePath` 找到并加载模块，不需要 `Import-Module`

  ***No manual import needed**: PowerShell auto-loads the module from `$env:PSModulePath` the first time you type `cct` — no `Import-Module` required.*

**更新模块**

*Update*

```powershell
# 查询并安装最新版（已是最新版会直接告知）
# Check for and install the latest version (reports when already up to date)
cct update
```

- 更新前先确认当前版本：`cct -v`

  *Check the current version first: `cct -v`.*
- 若模块已在本会话加载，更新后需**重开终端**（或先 `Remove-Module ClaudeCodeTask` 再重新输入 `cct`）才会生效

  *If the module is already loaded in the session, **reopen the terminal** after updating (or `Remove-Module ClaudeCodeTask` and type `cct` again).*

手动更新（`cct update` 不可用时的备选）：

*Manual update (fallback when `cct update` is unavailable):*

```powershell
# 更新到最新版
# Update to the latest version
Update-Module -Name ClaudeCodeTask

# 若上一命令因权限报错，显式指定用户级作用域重试
# If the command above fails on permissions, retry with an explicit user scope
Update-Module -Name ClaudeCodeTask -Scope CurrentUser -Force
```

**卸载模块**

*Uninstall*

```powershell
Uninstall-Module -Name ClaudeCodeTask
```

### 方式二：从代码仓库安装（体验源码 / 开发调试）

*Option 2: install from the source repository (try the code / development)*

```powershell
git clone https://github.com/hjkl950217/ClaudeCodeTask.git
cd ClaudeCodeTask

# 将模块加载追加到 PowerShell profile
# Append the module load to your PowerShell profile
Add-Content -LiteralPath $PROFILE -Value "`nImport-Module `"$PWD\ClaudeCodeTask.UI\ClaudeCodeTask.psm1`""
```

重开终端即生效。改代码后重开终端加载新版。

*Reopen the terminal to apply. Reopen again after code changes to load the new version.*

### 中国大陆网络访问说明

*Access from mainland China*

`Install-Module` 默认从官方源 `https://www.powershellgallery.com/api/v2` 拉取，**无需额外添加或切换源**。该端点**没有官方中国镜像**，在大陆跨网环境下可能偶发连接超时或 DNS 解析失败（与本仓库无关，任何 PSGallery 模块都会遇到）。

*`Install-Module` pulls from the official feed `https://www.powershellgallery.com/api/v2` by default — **no extra source to add or switch**. That endpoint has **no official China mirror**, so cross-network timeouts or DNS failures can happen from the mainland (unrelated to this repo; every PSGallery module hits this).*

若遇到超时 / 无法解析，按以下顺序处理：

*If you hit timeouts / resolution failures, try in this order:*

**1. 配置代理**（推荐，最通用）

*1. Configure a proxy (recommended, most universal)*

PowerShell 的 NuGet 提供程序遵循系统代理设置，设置后即可正常访问：

*PowerShell's NuGet provider follows the system proxy settings:*

```powershell
# 临时设置（当前终端生效）
# Temporary settings (current terminal only)
$env:HTTP_PROXY  = 'http://127.0.0.1:7890'
$env:HTTPS_PROXY = 'http://127.0.0.1:7890'

# 或用系统「设置 → 网络和 Internet → 代理」开启代理后重开终端
# Or enable the proxy in System Settings → Network & Internet → Proxy, then reopen the terminal
Install-Module -Name ClaudeCodeTask -Scope CurrentUser
```

> **有代理软件（Clash / v2rayN 等）的用户**：无需全局代理，直接在代理软件的「分流规则」里把 `powershellgallery.com` 加入走代理即可。这样只代理这一个域名，其余流量不受影响；地址 `api/v2` 与网页同域名，只加主域 `powershellgallery.com` 即覆盖安装请求。

> *With proxy software (Clash / v2rayN etc.): no global proxy needed — just add `powershellgallery.com` to the software's routing rules. Only that domain goes through the proxy; `api/v2` shares the domain with the website, so the main domain alone covers install requests.*

**2. 离线安装**（无代理时的兜底）

*2. Offline install (fallback when no proxy)*

从 [PowerShell Gallery 页面](https://www.powershellgallery.com/packages/ClaudeCodeTask) 手动下载 `.nupkg` 文件，然后把压缩包内的模块目录解压到用户模块路径：

*Download the `.nupkg` from the [PowerShell Gallery page](https://www.powershellgallery.com/packages/ClaudeCodeTask) manually, then extract the module directory inside it into your user module path:*

```powershell
# 下载 ClaudeCodeTask.0.7.0.nupkg 后，把 .nupkg 当作 zip 解压，
# 将其中的模块目录放到用户模块路径（模块目录名必须是 ClaudeCodeTask）
# Download ClaudeCodeTask.0.7.0.nupkg, extract it as a zip, and place the module
# directory it contains into your user module path (the directory must be named ClaudeCodeTask)
Expand-Archive -LiteralPath .\ClaudeCodeTask.0.7.0.nupkg -DestinationPath .\cct-pkg
Copy-Item -Recurse -Force .\cct-pkg\ClaudeCodeTask "$HOME\Documents\PowerShell\Modules\ClaudeCodeTask"
```

> `Install-Module -Name <本地路径.nupkg>` 在 PowerShellGet 2.x 上不认本地文件路径，会把路径当作包名去搜索并报 `No match was found`，所以离线安装走手动解压。

> *`Install-Module -Name <local .nupkg>` does not accept a local file path on PowerShellGet 2.x — it treats the path as a package name, searches for it, and fails with `No match was found`. Hence the manual extraction above.*

安装后同样以 `cct` 命令使用。

*Use the `cct` command afterwards, same as above.*

## 使用

*Usage*

```powershell
# 打开全屏选择器（不带过滤词）
# Open the full-screen selector (no filter)
cct

# 打开选择器并预填过滤词
# Open the selector with a pre-filled filter
cct ui <关键词>
```

命令一览：

*Commands:*

| 命令 | 说明 |
|------|------|
| `cct` / `cct ui [过滤词]` | 打开全屏交互式选择器 |
| `cct list [过滤词...]` | 列出全部任务。多个词用空格分隔，按整体做子串匹配 |
| `cct find <过滤词>` | 查找会话，按会话标题、所属目录名或路径匹配 |
| `cct run [选项] (-i <会话id> \| <过滤词>)` | 定位并启动会话。唯一匹配则直接启动；多个匹配列出候选；无匹配报错 |
| `cct clear [-cc] [选项]` | 清理扫描缓存或多条会话，见下方选项表 |
| `cct update` | 查询并安装最新版 |
| `cct help` / `cct -h` | 显示全局帮助 |
| `cct version` / `cct -v` | 显示版本 |

`cct` 与 `cct help` / `cct version` 的选项：

*Options for `cct`, `cct help` and `cct version`:*

| 选项 | 说明 |
|------|------|
| `-h, --help` | 显示帮助。加在子命令后显示该子命令的帮助，如 `cct run -h` |
| `-v, --version` | 显示版本 |

`cct list` / `find` / `run` 的选项（写在子命令之后）：

*Options for `cct list` / `find` / `run` (written after the subcommand):*

| 选项 | 说明 |
|------|------|
| `--json` | 以 JSON 输出结果（`list` / `find`） |
| `-i, --id <会话id>` | 按会话 ID 精准直达，绕过关键词匹配（`run`） |
| `--dry-run` | 演练运行，显示将执行的命令但不真正启动（`run`），不切换当前目录 |

> 选项必须写在子命令之后，用错子命令会直接报错。写成 `cct --json list` 报「未知选项」，写成 `cct list -i <id>` 报「不能用于 cct list」。

> *Options must follow the subcommand, and using one with the wrong subcommand is an error. `cct --json list` reports an unknown option; `cct list -i <id>` reports that the option cannot be used with `cct list`.*

> stdin 不是终端时（管道、脚本、CI），`cct` 与 `cct ui` 自动降级为输出任务列表，不会进入全屏选择器。

> *When stdin is not a terminal (pipes, scripts, CI), `cct` and `cct ui` fall back to printing the task list instead of opening the full-screen selector.*

`cct clear` 选项：

*`cct clear` options:*

| 选项 | 说明 |
|------|------|
| `-cc` | 清理多余会话（不与清缓存同用；用此参数时不动 cct 缓存） |
| `-y, --yes` | 跳过删除前的 y/N 确认 |
| `--keep <数>` | 每目录保留的最新会话个数（默认 1） |
| `--min <行数>` | 会话有效行数阈值，「对话次数」按 .jsonl 行数近似（默认 20） |
| `--dry-run` | 只打印预览，不删除。仅对 `-cc` 生效；不带 `-cc` 时会被忽略并照常清缓存 |

> 在脚本或 CI 等非交互环境里，`cct clear -cc` 不加 `--yes` 时只打印清单、不删除，避免管道内容被当作确认输入。

> *In non-interactive environments such as scripts or CI, `cct clear -cc` without `--yes` only prints the list and deletes nothing, so piped input is never mistaken for a confirmation.*

> `-cc` 的删除是永久的，不进回收站。删除前务必核对清单。选择器里按 `d` 删除走的是回收站，两者不同。

> *`-cc` deletion is permanent — files do not go to the recycle bin. Check the list before confirming. Deleting with `d` inside the selector goes to the recycle bin instead.*

选择器操作：

*Selector controls:*

| 操作 | 效果 |
|------|------|
| ↑↓←→ | 上下左右移动 |
| Enter | 确认选择 |
| Esc | 取消退出 |
| 输入文字 | 实时过滤（中文需输入法提交后过滤） |
| Backspace | 删除上一个过滤字符 |
| `d` / `Delete` | 删除选中卡片对应的**整个目录**（含记忆文件夹与附属会话），进确认屏后 `y`/回车/`d` 执行、`n`/`Esc` 取消。删除走 Windows 回收站，可在回收站还原。搜索框有内容时 `d` 照常输入，要删就用 `Delete` |

## 配置

*Configuration*

以下配置在首次运行时**自动生成**到 `~/.cct/config.json`，**无需手动创建**；需要自定义时再编辑该文件，保存后下次运行 `cct` 即生效，无需重启终端：

*The config is **auto-generated** to `~/.cct/config.json` on first run — **no manual creation needed**; edit the file to customize, and it takes effect on the next `cct` run, no terminal restart needed.*

```json
{
  "launchCommand":      "claude -c",
  "resumeCommand":      "claude --resume {sessionId}",
  "excludePathPatterns":["AppData\\Local\\Temp"],
  "minUserMessages":    10,
  "includeFolderFind":  0
}
```

| 字段 | 默认 | 说明 |
|------|------|------|
| `launchCommand` | `claude -c` | 选中卡片时的启动命令，文件夹项与会话项通用；`cct run <过滤词>` 也用它 |
| `resumeCommand` | `claude --resume {sessionId}` | 仅 `cct run -i <会话id>` 的精确恢复用，`{sessionId}` 自动替换。交互式选卡不走这条 |
| `excludePathPatterns` | Temp | 排除路径模式，按 PowerShell 通配符匹配（`*` `?` `[` 有意义）。`.claude/worktrees` 由内置规则固定排除，不在此列 |
| `minUserMessages` | 10 | 自动生成标题会话的显示阈值（真实用户输入条数 ≥ 此值才出卡）。仅对没有命名会话的目录生效；命名会话与碎片升格卡不受限制 |
| `includeFolderFind` | 0 (仅会话) | 0 = 只列出会话（默认）；1 = 额外列出没有任何会话的目录（同目录已有会话时不重复列出） |

> **关于 `--dangerously-skip-permissions`**：默认启动命令**不带**该参数。它会跳过 [Claude Code](https://claude.ai/code) 的所有权限确认（工具调用、文件写入、命令执行等直接放行），有安全风险。除非你明确需要完全无人值守，否则不要添加。

> *About `--dangerously-skip-permissions`: the default launch command does **not** include it. It skips all Claude Code permission prompts (tool calls, file writes, command execution all pass through) and is a security risk. Don't add it unless you truly need fully unattended runs.*

## 数据来源

*Data source*

读取 `~/.claude/projects/` 目录下的会话历史文件（`.jsonl`），按项目根自动归组，零配置。项目根 = 从会话启动目录向上最近的含 `CLAUDE.md` 或 `AGENTS.md` 的目录，找不到则用启动目录本身。

*Reads session history files (`.jsonl`) under `~/.claude/projects/`, auto-grouped by project root — zero config. The project root is the nearest ancestor of the session start directory containing `CLAUDE.md` or `AGENTS.md`, falling back to the start directory itself.*

除读取会话文件外，cct 在 `~/.cct/` 下写两个自己的文件：`config.json`（配置）与 `cache.json`（扫描缓存）。启动 claude 时还会在系统临时目录短暂生成一个 stderr 重定向文件，正常退出后删除。这些都不改动 Claude Code 的会话文件。

*Besides reading session files, cct writes two files of its own under `~/.cct/`: `config.json` (configuration) and `cache.json` (scan cache). Launching claude also briefly creates a stderr redirect file in the system temp directory, removed after a normal exit. None of these touch Claude Code's session files.*

## 开发

*Development*

### 手动加载本地运行（临时终端，不改 profile）

*Manual local run (temporary terminal, no profile changes)*

```powershell
# 从仓库检出目录直接加载模块并启动选择器（无需安装）
# Load the module straight from the checkout and start the selector (no install needed)
Import-Module "$PWD\ClaudeCodeTask.UI\ClaudeCodeTask.psm1" -Force
cct

# 改过 UI 代码后重新加载再试（-Force 强制重连）
# Reload after UI code changes (-Force forces a reconnect)
Import-Module "$PWD\ClaudeCodeTask.UI\ClaudeCodeTask.psm1" -Force
cct
```

- `-Force` 覆盖已加载的旧版本模块，改 UI 层代码后不必重开终端

  *`-Force` replaces the loaded old module — no terminal restart needed after UI-layer code changes.*
- UI 层为 PowerShell 源码，改动即时生效；**内核层（`ClaudeCodeTask.Core/*.cs`）是预编译 dll**，改 C# 后需跑 `ClaudeCodeTask.Core\build.ps1` 重新编译，然后**新开终端**才生效

  *The UI layer is PowerShell source, effective immediately; the **kernel (`ClaudeCodeTask.Core/*.cs`) is a pre-compiled dll** — run `ClaudeCodeTask.Core\build.ps1` to rebuild after C# changes, then **open a new terminal** for it to take effect.*
- 内核 dll 的 AssemblyName 与版本号固定，同进程内无法卸载或替换同名程序集（换类名也绕不过，按程序集标识去重），所以只能新开终端

  *The kernel dll has a fixed assembly name and version; .NET cannot unload or replace a same-named assembly in-process (renaming the class does not help — deduplication is by assembly identity), so a new terminal is the only way.*
- 手动运行占用当前终端（全屏），退出后回到原 shell

  *Manual run takes over the current terminal (full-screen); the original shell is restored after exit.*

### 跑测试（Pester 6）

*Run tests (Pester 6)*

```powershell
pwsh -NoProfile -Command "Import-Module Pester -MinimumVersion 6.0.0; Invoke-Pester -Path 'tests' -Output Minimal"

# 单文件测试（界面层最常改）
# Single-file test (the UI layer changes most often)
pwsh -NoProfile -Command "Import-Module Pester -MinimumVersion 6.0.0; Invoke-Pester -Path 'tests\Selector.Tests.ps1' -Output Detailed"
```

- 测试覆盖：16 个测试文件，287 个测试用例（其中 `RealData.Tests.ps1` 依赖本机真实会话数据，CI 排除后跑 15 文件 282 例）

  *Coverage: 16 test files, 287 test cases (`RealData.Tests.ps1` depends on real local session data; CI excludes it and runs 15 files / 282 cases).*
- 涵盖：数据提取、聚合、搜索、选择器渲染、配置、启动执行、缓存、清理（clear）、命令式路由

  *Covers: data extraction, aggregation, search, selector rendering, config, launching, cache, cleanup (clear), command routing.*

### 项目结构

*Project structure*

```text
├── .github/           # GitHub 集成（CI 测试 + 发布工作流 + issue 模板）
│   └── workflows/     ci.yml（push/PR 跑 Pester）+ release.yml（tag 触发：发 PSGallery + 建 GitHub Release）
├── ClaudeCodeTask.Core/ # C# 内核（预编译 dll，改动内核后跑该目录 build.ps1 重新编译）
│   ├── CctScannerV6.cs        并行读盘扫描 + 会话血缘 + 最后真实输入时间
│   ├── CctScannerV5.cs        上一版扫描器（类名版本化约定，旧类型保留）
│   ├── CctScannerV4.cs        再上一版扫描器（同上，保留）
│   ├── CctSpinner.cs          加载动画
│   ├── CctConsoleMode.cs      控制台模式（TTY 保持）
│   ├── build.ps1              内核编译脚本（产物同时拷到 Core/lib 与 UI/lib）
│   ├── ClaudeCodeTask.Core.csproj   net8.0（PowerShell 7.6 可直接加载）
│   └── lib/ClaudeCodeTask.Core.dll   编译产物（随仓库提交）
├── ClaudeCodeTask.UI/ # UI 外壳（模块名 = 包名 = ClaudeCodeTask，命令 = cct）
│   ├── Cct.ps1            主入口
│   ├── Command.ps1        命令式模式（子命令路由、参数解析、帮助文本）
│   ├── Data.ps1           数据层（调用 Core dll，并行 + 增量缓存）
│   ├── Selector.ps1       界面层（全屏卡片网格，行 diff 重绘）
│   ├── Launcher.ps1       执行层（启动/恢复 claude）
│   ├── Clear.ps1          清理层（cct clear：清缓存 / 清理多余会话）
│   ├── Config.ps1         配置读写
│   ├── Display.ps1        显示工具（中文/emoji 宽度按 East Asian Width 判定）
│   ├── Spinner.ps1        加载动画
│   ├── ClaudeCodeTask.psd1  模块清单
│   ├── ClaudeCodeTask.psm1  模块声明（导出 cct 命令）
│   └── lib/ClaudeCodeTask.Core.dll  模块运行期加载的内核 dll
├── tests/           # Pester 测试（16 文件）
│   └── fixtures/     测试夹具（fake-claude.ps1，模拟 claude 的降级链行为）
├── release-notes/   # 各版本发版正文（release.yml 按 tag 读取 <tag>.md 作为 Release 正文）
├── image/           # README 截图
├── 经验和文档/       # 长期保存的排查复盘、决策记录（随仓库推送）
│   └── 性能调试/      性能探针复盘（claude 接管时序）
├── AGENTS.md                 项目协作约定与设计约束
├── build-metadata.json       版本号 / 发版说明 / 构建代理的唯一编辑点
├── StampMetadata.ps1         把元数据盖章进 psd1
├── sync-to-installed.ps1     把仓库改动同步到本机已安装的模块副本
├── LICENSE
└── README.md
```

## 友情链接

*Links*

- [Claude Code](https://github.com/anthropics/claude-code) —— Anthropic 官方命令行工具

  *Anthropic's official CLI.*
- [LINUX DO](https://linux.do) —— 新的理想型技术社区

  *A new ideal tech community.*

## 许可

*License*

本项目以 [MIT](LICENSE) 许可发布。

*This project is released under the [MIT](LICENSE) license.*
