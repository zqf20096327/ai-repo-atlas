# kostin-ak/ai-autopilot-mcp

⭐ 13 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/kostin-ak/ai-autopilot-mcp) · 个人维护

**给 AI agent 提供 Windows 桌面 UI 自动化的 MCP 服务器**

以 MCP 服务器形式运行的工具：通过本地 WebSocket 分为 MCP 网关与 PyQt6 HUD 叠加守护进程两个进程，为 LLM 客户端提供 41 个工具，包括窗口与显示器枚举、屏幕截图、UI Automation 无障碍树语义快照、元素查找与操作、鼠标键盘输入等。提供 HUD 坐标网格、会话状态标识（IDLE/AI_ACTIVE/USER_OVERRIDE）、人工干预检测，以及快照的时间/节点预算与续读 token 机制。仅支持 Windows 10 2004+ 或 Windows 11，依赖 Python 3.11-3.13，通过 install.bat 或 pip editable 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 个 MCP 工具：窗口枚举、截图、UIA 语义快照、元素查找与操作、输入控制
- 基于 UI Automation 的无障碍优先操作层，快照带时间/节点预算与续读 token
- PyQt6 HUD 叠加层、WDA_EXCLUDEFROMCAPTURE 防截捕获、人工干预检测器
- 提供 Claude Code、Claude Desktop、Cursor、Kilo、Google Antigravity 的配置示例

## 适用场景

- 让支持 MCP 的 LLM 客户端代为操作 Windows 桌面应用
- 通过无障碍树读取界面元素坐标以进行点击与输入
- 需要观察 AI 与人工接管状态并在两者间切换的自动化流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Автономная система компьютерного зрения и физического ввода для LLM-агентов. Оснащена визуальным HUD-оверлеем на PyQ
> L51: ## Подключение к LLM-клиентам (MCP)
> L118: Всего 41 инструмент. Описания инструментов, которые видит модель, на английском;

## 星数曲线

```mermaid
xychart-beta
    title "kostin-ak/ai-autopilot-mcp 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3 --> 14
    line [4, 11, 13, 13]
```

2026-11-30 4 → 2026-12-04 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c0aa3a45047c` · [字段定义](../../DATASET.md)*
