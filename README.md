# weintek-mcp

> **MT8106iP + LS 项目适配版**：基于 hanlele888/weintek-mcp（MIT，保留原作者归属）。
> 目标环境 EasyBuilder Pro V6.10.02.497s、MT8106iP 1024×600、
> LS XBM/XBC/XGK CPU DIRECT（COM1 RS-232 115200-8N1，设备名保持默认）、
> 155 地址标签、12 条报警、窗口 W10–W19。
> ⚠️ 内置 421s 模板在 497s 报「剪贴簿内容无效或不被支持」，须在本机重抓 13 个模板；
> LS 驱动 ID 尚未抓取确认，禁止编造。详见 [docs/MT8106-LS.md](docs/MT8106-LS.md)。

**Local MCP Server for Weintek EasyBuilder Pro — AI-Native Industrial HMI Automation**  
**威纶通 EasyBuilder Pro 本地 MCP Server —— 面向非标自动化与工控工程师的 AI 原生组态工具**

> **Zero proprietary `.emtp` binary patching · Zero pixel-guessing · Native `EBClipboardObject` lossless batch paste · Full `Ctrl+Z` Undo & official compilation loop.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20(.NET%2010)-0078D6.svg)](#环境要求)
[![Target HMI](https://img.shields.io/badge/HMI-Weintek%20MT%20%2F%20iE%20%2F%20iP-26C281.svg)](#支持机型与驱动)
[![Gitee Mirror](https://img.shields.io/badge/中国大陆镜像-Gitee%20极速下载-C71D23.svg)](https://gitee.com/hanlele888/weintek-mcp)

---

## 项目简介 / Overview

`weintek-mcp` 是一个基于 **Model Context Protocol (MCP)** 的 Windows 本地服务（纯 C# / `.NET 10`，**零第三方 NuGet 依赖**），让 Claude / Gemini / Antigravity / Cursor 等 AI 编程助手能够像资深电气工程师一样直接操控 **威纶通 EasyBuilder Pro**：

- **无损原生剪贴板直贴引擎**：通过逆向并严格序列化 EBPro 原生 MFC `EBClipboardObject`（`CObList`）二进制流，一次性将几十至数百个画面元件以 `(+0, +0)` 零偏移精确坐标粘贴进画布，100% 兼容原生 `Ctrl+Z` 撤回与官方元件 ID 分配，**绝不直接篡改 `.emtp` 私有工程文件**。
- **零像素窗口调度**：基于 Win32 `WM_COMMAND` / `WM_MDIACTIVATE` 实现毫秒级多窗口列举、新建、切换、配置底层叠加窗口（Underlay）与弹出窗口属性，彻底告别低效脆弱的视觉找图点击。
- **全闭环工程自动化**：内置官方 **BIFF8 `.xls` 报警/事件表生成器**、**文字标签库 CSV 导入**、**KEYENCE KV-8000/KV-X 符号标签导入**、**一键保存编译** 与 **离线模拟（`gui_e30.exe`）截屏核验**。
- **支持大批量整机出图**：既可作为 MCP Server 供 AI 对话直接调用，也支持 Python 通过 stdio JSON-RPC 或 `--cli` 驱动，实测 **60+ 页整线 HMI 批量重贴仅需约 4~5 分钟**。

---

## 一句话让 AI 自动安装并接管 EasyBuilder Pro

如果你使用 **Antigravity / Cursor / Claude Code / Windsurf / Cline / Codex** 等支持本地终端与 MCP 的 AI 客户端，直接复制下面这段话发给你的 AI，它会自动下载/编译、写入 MCP 配置并学习全部绘制规范：

```text
请帮我自动安装并配置开源的威纶通 EasyBuilder Pro MCP 工具：
- 中国大陆极速镜像 (Gitee)：https://gitee.com/hanlele888/weintek-mcp
- GitHub 主仓库：https://github.com/hanlele888/weintek-mcp

请按以下步骤自主完成，遇到需要我重载 MCP 或打开软件时再提示我：
1. 优先从 Gitee 镜像（或 GitHub Releases）下载最新版压缩包并解压到 D:\tools\weintek-mcp（本机已有 .NET 10 Desktop Runtime 时优先下 ~200KB 的 lite.zip，无运行时则下 standalone.zip；若偏好源码编译则直接 git clone https://gitee.com/hanlele888/weintek-mcp.git 并执行 dotnet build src\WeintekMcp\WeintekMcp.csproj -c Release -o dist）；
2. 将 WeintekMcp.exe 注册到当前 AI 客户端的 MCP 配置文件（自动探测本机 EasyBuilder Pro 安装目录写入 EBPRO_DIR，并确认同级存在 templates\*.bin）；
3. 仔细阅读仓库里的 README.md 与 docs/CLIPBOARD_PROTOCOL.md，严格遵循绘制规范（绝不直接篡改 .emtp、工程路径不含连字符、使用 eb_manage_window 零像素切窗、使用 eb_paste_objects 批量零偏移直贴）；
4. 提示我重载 MCP 并打开 EasyBuilder Pro 后，先调用 eb_get_project_info 确认连接成功，随后听我指令开始自动绘制与编译 HMI 画面。
```

**装好后首句测试指令示例**：

```text
先调用 eb_get_project_info 读取我当前打开的 EasyBuilder Pro 工程，然后参考 examples/demo_press_station.json 的深色工业风格，在 Window 10 帮我画一页 1024x600 的设备主监控画面（含启停复位、运行状态灯、产量只读显示和长按2s清零按钮），贴完后自动编译并截图给我看效果。
```

---

## 架构原理

```mermaid
flowchart LR
    AI["AI 客户端 (Antigravity / Claude / Cursor)"] <-->|"MCP (Stdio JSON-RPC)"| MCP["WeintekMcp.exe (.NET 10)"]
    MCP --> CLIP["EbClipboardEngine\n原生 EBClipboardObject 序列化"]
    MCP --> WIN["EbProbeDriver\nWin32 WM_COMMAND / UIA"]
    MCP --> TBL["EbTableGenerator\nBIFF8 .xls / CSV / Variable.txt"]
    CLIP -->|"剪贴板无损直贴 (+0,+0)"| EBP["EasyBuilder Pro"]
    WIN -->|"窗口管理 / 编译 / 离线模拟"| EBP
    TBL -->|"官方导入对话框"| EBP
```

---

## 支持机型与驱动

> ⚠️ **版本与系列兼容必读（避免报错「剪贴簿内容无效或不被支持」）**：
> 1. **EasyBuilder Pro 版本要求**：必须为 **`V6.10.02.421s` 或更新版本**（EBPro 只向下兼容、不向上兼容，低于 `V6.10.02` 会拒绝新版剪贴板头；若必须使用旧版，请先用 `eb_capture_template` 在本机重抓 13 个基础模板）。
> 2. **HMI 机型系列要求**：内置母版适用于传统 **MT / iE / iP 系列**（如 `MT8102iE`、`MT8102iP`、`TK6071iP`），**不直接兼容 `cMT / cMT-X` 系列**（v1.7.0 起粘贴前会自动检测并给出提示）。

- **多品牌 PLC 驱动（v1.7.0 动态设备头，开箱即用）**：
  - **`Local HMI`**：`LB`、`LW`、`RW`、`RW_A`（与 PLC 品牌无关，100% 通用）
  - **`KEYENCE KV-8000/KV-X`（Symbolic，驱动 ID `0x024B / 587`）**：`BOOL / INT / UINT / DINT / UDINT / REAL / STRING` 全类型实机验证 `0 错误`
  - **`OMRON EtherNet/IP (NJ/NX Series)`（Symbolic，驱动 ID `0x01BD / 445`）**：`VAR://` 符号标签（`BOOL / SINT / INT / UINT / DINT / UDINT / REAL / LREAL / STRING`）全类型实机验证 `0 错误`（支持简写 `"OMRON NJ/NX"` 自动规范化）
  - 其他品牌 PLC 也可通过 1 分钟抓包获取驱动 ID 轻松扩展至 `KnownDriverIds`

---

## 支持的原生画面元件与高级属性

| JSON `type` | 对应 EBPro 元件 | 已验证参数化能力 |
| :--- | :--- | :--- |
| `rect` | 矩形 (`CDrawObject`) | 坐标、填充色、边框色（任意 HEX RGB） |
| `text` | 文字 (`CPartObject`) | 字体（推荐 `黑体`）、字号、颜色、精准左/中/右对齐、权限隐藏、**寄存器安全启用条件** |
| `bit_lamp` | 位状态指示灯 | 双态填充/边框/文字/颜色、PLC `BOOL` / `Local HMI LB`、权限隐藏、**寄存器安全启用条件** |
| `set_bit` | 位状态设置元件 | 开关模式 (`on`/`off`/`toggle`/`momentary`)、**原生最短按压时间 (`holdTimeSec`: 0.1~60s)**、权限与无权限弹窗、**寄存器安全启用条件** |
| `toggle_switch` | **位状态切换开关 (v1.8.0)** | **单元件按钮+双态变色反馈**、支持 **`writeDevice`/`writeAddrType`/`writeAddress` 跨设备读写地址分离**、开关模式、长按防误触 (`holdTimeSec`)、权限与弹窗、**寄存器安全启用条件** |
| `word_lamp` | **多状态指示灯 (v1.9.0)** | **动态 `2..64` 状态 (`states`)**、每态独立文字颜色 (`stateTextColors`)、PLC 字符号 (`UINT`/`INT`/`DINT`) / `Local HMI LW`、权限隐藏、**寄存器安全启用条件** |
| `word_switch` | **多状态切换开关 (v1.9.0)** | **动态 `2..64` 状态 (`states`)**、支持跨设备读写分离 (`writeDevice`/`writeAddress`)、长按防误触 (`holdTimeSec`)、权限与弹窗、**寄存器安全启用条件** |
| `option_list` | **项目选单 / 下拉列表 (v1.9.0)** | **`dropdown`（下拉式选单）与 `list`（清单）双模式**、动态 `1..64` 选项 (`items`)、背景色 (`bgColor`)、PLC 字符号 / `LW`、权限与弹窗、**寄存器安全启用条件** |
| `numeric` | 数值显示 / 输入 | `readOnly` 只读切换、多品牌 PLC 5 类数值格式、整数/小数位、**内插法线性缩放 (`scaleMode=1`)**、**固定/动态上下限 (`devMin`/`devMax`/`dynamicLimit`)**、权限与弹窗、**寄存器安全启用条件** |
| `ascii` | 字符显示 / 输入 | `readOnly` 只读/输入切换、PLC `STRING` / `LW`、**精确地址字长 (`wordCount`, 单位：字)**、权限与弹窗、**寄存器安全启用条件** |
| `func_key` | 功能键 | `change`(换基本窗) / `popup`(弹出窗) / `close` / `back`、`targetWindow`、权限与无权限弹窗、**寄存器安全启用条件** |

> 💡 **v1.8.0 安全互锁与全属性回读亮点**：
> - **寄存器安全启用条件 (`enableAddress`)**：所有 `CPartObject` 元件均支持原生的「安全 → 开启/关闭：使用寄存器状态/数值」，可指定 `enableDevice` / `enableAddrType` / `enableAddress`、`enableWhenOff`（ON 启用或 OFF 启用）及 `disableBehavior`（`disable` 仅禁操作 / `hide` 关闭时隐藏 / `gray` 灰阶显示文字）。
> - **`eb_read_window` 全属性反向解码**：读取人工修改后的画布时，可直接还原 `toggle_switch` 读写双地址、按钮 `switchMode` 与 `holdTimeSec`、权限类别/隐藏/弹窗、寄存器安全互锁条件、`numeric` 固定与动态上下限/内插法缩放/位数格式、`ascii` 字长与 `func_key` 目标窗口。

---

## MCP 工具清单（14 个工具）

| 工具名 | 功能说明 |
| :--- | :--- |
| `eb_get_project_info` | 读取当前打开工程名、HMI 机型分辨率、当前激活窗口号与可用母版列表 |
| `eb_manage_window` | 零像素窗口管理：`list` / `create` / `switch` / `configure` / `batch_underlay` / `delete` / `close_active` |
| `eb_paste_objects` | 批量生成 N 个元件并按实际 PLC 驱动动态重写设备头，打包为单个 `EBClipboardObject` 零偏移直贴至当前窗口（内置版本/cMT 预检与报错捕获） |
| `eb_read_window` | 反向解码当前窗口全部或选中元件为结构化 JSON（完整读取坐标、双地址、权限、寄存器安全条件、按钮模式/长按、数值上下限与缩放、字符字长、切页目标） |
| `eb_capture_template` | 抓取当前画布选中元件的原生剪贴板流存为 `templates/<name>.bin` 母版 |
| `eb_import_kvx_tags` | 导入 KEYENCE KV-X `Variable.txt` 或结构化符号清单 |
| `eb_import_event_log` | 自动生成官方 29 列 BIFF8 `.xls` 报警/事件登录表并导入 |
| `eb_import_label_lib` | 生成文字标签库 CSV 并导入 |
| `eb_compile` | 自动存盘并触发 `F5` 编译，解析错误数与 `.exob` 路径 |
| `eb_simulate` | 启动/停止离线模拟器（`gui_e30.exe`）并截取模拟运行画面 |
| `eb_screenshot` | 截取 EasyBuilder Pro 主窗口、弹窗或离线模拟器 PNG 截图 |
| `eb_probe_windows` | 枚举 EBPro 相关进程的所有可见窗口与句柄 |
| `eb_dump_ui_tree` | 有限深度 UIA 控件树诊断导出 |
| `eb_ui_action` | 底层 UIA/Win32 动作兜底 |

---

## 快速上手（3 分钟跑通）

### 环境要求
- Windows 10 / 11 (x64)
- 已安装 **EasyBuilder Pro**（如 V6.10.x）
- 若从源码编译：安装 [.NET 10 SDK](https://dotnet.microsoft.com/)（若直接下载 GitHub Releases 预编译包则无需 SDK）

### 1. 下载预编译包或从源码编译

- **中国大陆高速下载（Gitee 镜像）**：https://gitee.com/hanlele888/weintek-mcp/releases
- **GitHub Releases**：https://github.com/hanlele888/weintek-mcp/releases
  - `weintek-mcp-v*-win-x64-lite.zip`（**约 200KB，推荐**，秒下；需本机已装 [.NET 10 Windows Desktop Runtime](https://dotnet.microsoft.com/)）
  - `weintek-mcp-v*-win-x64-standalone.zip`（免运行时独立全量包，适合离线工控机解压即用）

或直接从源码编译（中国大陆推荐克隆 Gitee 镜像）：
```powershell
# 中国大陆推荐 Gitee 极速克隆（海外可使用 https://github.com/hanlele888/weintek-mcp.git）
git clone https://gitee.com/hanlele888/weintek-mcp.git
cd weintek-mcp
dotnet build src\WeintekMcp\WeintekMcp.csproj -c Release -o dist
```
编译完成后，`dist\WeintekMcp.exe` 与 `dist\templates\*.bin` 会自动就位。

### 2. 配置到你的 AI 客户端（Antigravity / Claude Desktop / Cursor）
在 MCP 配置文件（参考 [examples/mcp_config.example.json](examples/mcp_config.example.json)）中添加：
```json
{
  "mcpServers": {
    "weintek-mcp": {
      "command": "D:\\path\\to\\weintek-mcp\\dist\\WeintekMcp.exe",
      "args": []
    }
  }
}
```
可选环境变量：
- `WEINTEK_MCP_TEMPLATES_DIR`：自定义 `templates\` 目录路径（默认自动定位可执行文件同级 `templates\`）
- `EBPRO_DIR`：EasyBuilder Pro 安装目录（默认自动探测 `C:\EBpro`、`D:\EBpro` 等常见路径）
- `WEINTEK_MCP_OUT_DIR`：截图与临时输出目录（默认 `%TEMP%\weintek-mcp-output`）

### 3. 运行 10 秒自带 Demo（无需 PLC）
1. 打开 EasyBuilder Pro，新建一个 `MT8102iE`（`1024×600`）空白工程（**注意：工程目录和文件名不可包含连字符 `-`**），停留在 `Window 10`；
2. 运行示例脚本：
   ```powershell
   python examples\batch_demo.py
   ```
3. 瞬间即可在画布上看到一整页深色工业风格「智能压装工位演示画面」（含状态指示灯、防误触长按 2 秒清零按钮、内插法毫秒转秒输入框、权限弹窗与字符串显示）。

---

## 声明式 JSON 元件示例

```json
[
  {
    "type": "toggle_switch",
    "x": 200, "y": 190, "w": 180, "h": 40,
    "device": "KEYENCE KV-8000/KV-X", "addrType": "BOOL", "address": "g_bCylWorkSensor",
    "writeDevice": "KEYENCE KV-8000/KV-X", "writeAddrType": "BOOL", "writeAddress": "g_bHmiCylWorkCmd",
    "switchMode": "momentary",
    "holdTimeSec": 0.5,
    "securityClass": "B",
    "enableDevice": "KEYENCE KV-8000/KV-X", "enableAddrType": "BOOL", "enableAddress": "g_bManualMode",
    "disableBehavior": "gray",
    "text": "夹爪松开", "text1": "夹爪夹紧到位",
    "fillColor": "#1B2C46", "borderColor": "#3FC1F0",
    "fillColor1": "#12382B", "borderColor1": "#26C281",
    "textColor": "#E8EEF7", "textColor1": "#26C281",
    "font": "黑体", "fontSize": 11, "align": "center"
  },
  {
    "type": "word_lamp",
    "x": 400, "y": 190, "w": 160, "h": 40,
    "device": "Local HMI", "addrType": "LW", "address": "10",
    "states": ["停机", "待机", "运行", "报警"],
    "stateTextColors": ["#8497B0", "#FFB300", "#26C281", "#FF5C5C"],
    "fillColor": "#152238", "borderColor": "#3FC1F0",
    "font": "黑体", "fontSize": 12
  },
  {
    "type": "option_list",
    "x": 580, "y": 190, "w": 220, "h": 40,
    "device": "Local HMI", "addrType": "LW", "address": "30",
    "listStyle": "dropdown",
    "items": ["配方1 - 常规", "配方2 - 加强", "配方3 - 试产"],
    "bgColor": "#0F1B2D", "textColor": "#3FC1F0",
    "securityClass": "B", "font": "黑体", "fontSize": 12
  },
  {
    "type": "set_bit",
    "x": 520, "y": 190, "w": 140, "h": 36,
    "device": "Local HMI", "addrType": "LB", "address": "20",
    "switchMode": "momentary",
    "holdTimeSec": 2.0,
    "securityClass": "B",
    "text": "清除当班计数", "text1": "清零中...",
    "textColor": "#FFB300", "textColor1": "#E8EEF7",
    "font": "黑体", "fontSize": 10, "align": "center"
  },
  {
    "type": "numeric",
    "x": 200, "y": 260, "w": 110, "h": 30,
    "device": "KEYENCE KV-8000/KV-X", "addrType": "DINT", "address": "g_diCylTimeoutMs",
    "digits": 2, "decimals": 1,
    "scaleMode": 1, "devMin": 0, "devMax": 99900, "scaleMin": 0, "scaleMax": 99.9,
    "securityClass": "C", "hideWhenNoAuth": true,
    "font": "Arial", "fontSize": 11, "align": "center",
    "fillColor": "#0F1B2D", "borderColor": "#2E4362", "textColor": "#3FC1F0"
  },
  {
    "type": "ascii",
    "x": 200, "y": 310, "w": 220, "h": 32,
    "device": "KEYENCE KV-8000/KV-X", "address": "g_sRecipeName",
    "readOnly": false, "wordCount": 10, "securityClass": "B",
    "text": "Recipe_01", "font": "黑体", "fontSize": 11, "textColor": "#E8EEF7", "align": "left"
  }
]
```

更多底层剪贴板二进制偏移与 A/B 逆向方法请查阅 [docs/CLIPBOARD_PROTOCOL.md](docs/CLIPBOARD_PROTOCOL.md)。

---

## 命令行调试模式 (`--cli`)

```powershell
# 探测当前打开的 EasyBuilder Pro 窗口
.\dist\WeintekMcp.exe --cli windows

# 读取当前工程信息
.\dist\WeintekMcp.exe --cli info

# 离线将 JSON 规格编译为原生剪贴板二进制包（便于调试与 diff）
.\dist\WeintekMcp.exe --cli build-clip examples\demo_press_station.json out_demo.bin

# 生成官方 29 列 BIFF8 .xls 报警表
.\dist\WeintekMcp.exe --cli gen-alarms alarms.json EventLog.xls
```

---

## 重要免责声明 / Disclaimer

- 本项目为社区独立开源工具，与 **威纶通（Weintek / Weinview）** 及 **基恩士（KEYENCE）** 无任何官方隶属、赞助或背书关系。
- 本工具仅通过 EasyBuilder Pro 官方公开的剪贴板粘贴、文件导入与窗口界面交互，不包含或分发任何第三方商业软件文件。
- **工业安全红线**：工业自动化设备涉及人身与财产安全。通过本工具及 AI 生成的任何 HMI 画面、地址映射、权限与安全逻辑，**必须由具备资质的电气工程师经过完整的离线仿真、逻辑核验与现场安全测试后，方可下载并投入实际生产设备运行**。作者不对任何因未经验证直接上线导致的设备故障或损失承担责任。

---

## Author & License

- Author: **wind.han** ([@hanlele888](https://github.com/hanlele888))
- License: [MIT License](LICENSE)
