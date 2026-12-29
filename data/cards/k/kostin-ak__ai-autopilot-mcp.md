# kostin-ak/ai-autopilot-mcp

⭐ 13 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/kostin-ak/ai-autopilot-mcp) · 个人维护

**给 AI agent 提供 Windows 桌面自动化能力的 MCP 服务器**

由守护进程与 MCP 网关两个进程组成的 Windows 桌面控制层：守护进程经 UI Automation 读取窗口树，无树时回退到像素截图与 OCR；向 agent 暴露 42 个工具，覆盖语义元素操作、物理输入、终端读写、屏幕文本查找、浏览器上下文与应用启动等。附带 HUD 覆盖层供操作者监督、物理输入打断保护与宿主进程输入屏蔽，所有动作写入 JSONL 轨迹。当前为 beta，支持 Windows 10 2004+/11 与 Python 3.11–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 42 个 MCP 工具：UIA 语义操作、物理输入、OCR、终端与浏览器上下文
- 优先走 UIA/MSAA 可访问性树，无树时回退像素与 OCR 路径
- HUD 覆盖层（操作者可见、agent 截图不可见）与物理输入打断暂停机制
- 宿主输入防护、风险分级、dry_run 与全量动作 JSONL 轨迹

## 适用场景

- 让 MCP 客户端（Claude Desktop/Cursor/Kilo）代为操作 Windows 应用界面
- 对无可访问性树的应用以截图与 OCR 方式定位屏幕文本
- 记录 agent 桌面操作轨迹以便事后审计

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: MCP-шлюз и фоновый демон для управления рабочим столом Windows. Демон наблюдает окна
> L5: агент получает 42 инструмента, а оператор видит каждое действие на экране.
> L15: - **MCP-шлюз** (`autopilot-mcp`) — регистрирует инструменты и проверяет аргументы.

## 星数曲线

```mermaid
xychart-beta
    title "kostin-ak/ai-autopilot-mcp 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 11, 13, 13]
```

2026-11-30 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9b3a0ab471bf` · [字段定义](../../DATASET.md)*
