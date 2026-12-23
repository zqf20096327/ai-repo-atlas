# NolanGrant556/Awaken

⭐ 10 · Go · MIT · 推送 2026-11-06 · [GitHub](https://github.com/NolanGrant556/Awaken) · 个人维护 · 中文 README

**面向桌面用户的本地优先 AI Agent 应用，提供工具调用与文件交付**

以 Go 编写本地 awaken-core、Electron+React 构建 Awaken Desktop 的智能体应用。用户在工作区中发起多轮任务，本地 Core 完成模型调用、工具执行、事件记录与恢复，交付 Excel/PDF/Markdown 等文件。支持多模型配置与推理强度选择、八个内置 Skill 包（Word/Excel/PPT/PDF 等）、MCP 运行时接入、长期记忆、Computer Use 桌面操作、定时任务与深度研究组队。移动端与编码工作台当前不支持。macOS 有正式开发入口，Windows 为前台开发脚本且实机验收未完成；需 npm install 安装依赖后运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 awaken-core 完成模型调用、工具执行与事件恢复，Desktop 托管无需单独运行
- 内置 Word/Excel/PPT/PDF 等八个 Skill 包，支持自装 Skill 与插件 ZIP 安装
- MCP 运行时（stdio/http/sse）、Outlook/钉钉/飞书连接器、Computer Use 桌面操作
- 长期记忆与 Dream、定时任务、@deep-research 多 Agent 组队调研

## 适用场景

- 让 Agent 整理数据生成 Excel 分析表和 Markdown 简报
- 配置多个模型供应商后在工作台切换调用
- 通过定时任务运行循环任务和固定提醒
- 连接 Outlook/钉钉/飞书处理邮件与协作消息

## 场景标签

`AI 助手` `GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Awaken 是一个本地优先的桌面智能体产品。它以 Awaken Desktop 为唯一产品使用面，在用户选择的工作区中组织多轮任务，由本地 `awaken-core` 完成模型调用、工具执行、事件记录与恢复，再把可验证的过程和交付
> L73: 当前主产品是 Electron + React 的 Awaken Desktop，主界面为 Run Workbench：

## 星数曲线

```mermaid
xychart-beta
    title "NolanGrant556/Awaken 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `7bafd51e89b8` · [字段定义](../../DATASET.md)*
