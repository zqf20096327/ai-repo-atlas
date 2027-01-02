# Carlos21062009/ghostframe

⭐ 12 · PowerShell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Carlos21062009/ghostframe) · 个人维护

**Windows 桌面 AI 代理：目标驱动的多步任务自动化**

基于 Electron 的 Windows 桌面 AI 代理应用：用户描述目标后生成持久化任务（mission），由具备桌面操作能力的代理通过多步执行完成，支持鼠标键盘自动化、隔离代理浏览器、文件/shell/Python 工具、多代理协作工作区、本地持久记忆、健康感知的供应商路由与故障转移、定时/文件/窗口等触发器，并配备敏感操作审批提示与全局终止开关。需自备 API key；v1.4.0 安装包与完整源码尚未附加到 Release 资产，仅提供发布包文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 目标驱动任务：保留目标、子任务、进度与状态，重复任务可续接
- Windows 桌面交互：鼠标键盘自动化、隔离代理浏览器、文件/shell/Python 工具
- 43 个供应商条目的路由目录，支持 OpenAI 兼容协议、健康感知路由与重试
- 人工监督机制：敏感操作审批、单代理停止控制与全局 kill switch（Ctrl+Alt+G）

## 适用场景

- 把一个目标交给 AI 代理在桌面上多步执行并逐步审批
- 配置多角色代理协作完成桌面工作流
- 通过定时、文件或窗口事件触发周期性自动化任务

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: GhostFrame is an AI-powered desktop agent for Windows. It turns an outcome you describe into a persistent mission, g
> L24: - **Desktop interaction** — Windows-oriented mouse and keyboard automation, an isolated agent browser, and tools fo
> L29: - **Provider routing and failover** — a catalog of 43 provider entries, OpenAI-compatible and other supported API p

## 星数曲线

```mermaid
xychart-beta
    title "Carlos21062009/ghostframe 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 14
    line [9, 13, 12, 12]
```

2026-12-28 9 → 2027-01-02 12（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `24d10acc24e1` · [字段定义](../../DATASET.md)*
