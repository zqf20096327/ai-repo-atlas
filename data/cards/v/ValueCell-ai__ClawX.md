# ValueCell-ai/ClawX

⭐ 7,584 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ValueCell-ai/ClawX) · [官网](https://claw-x.com) · 组织维护 · 中文 README

**给 OpenClaw AI 代理提供图形界面的桌面客户端**

基于 Electron + React 构建的桌面应用，嵌入 OpenClaw 官方运行时，把命令行方式的 AI 代理编排转为图形界面操作：提供向导式安装配置、可视化模型接入面板、Gateway 生命周期自动管理、多会话聊天界面（Markdown/语法高亮/KaTeX/@agent 路由）、代理创建管理、技能本地管理、定时任务、多通道消息集成（微信/钉钉）、本地计算机使用驱动（macOS 13+/Windows x64）。预置模型服务商配置，凭据存于系统钥匙串。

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

- 嵌入 OpenClaw 运行时，向导式安装替代 CLI 与配置文件
- 统一服务商配置面板，支持 OpenAI/Anthropic/Z.AI GLM 等与自定义服务商
- Cron 定时任务、技能系统与多通道管理（含腾讯微信通道插件与钉钉连接器）
- 本地 CUA CLI 支持窗口、辅助功能与桌面操作

## 适用场景

- 无需终端即可在桌面配置和运行 AI 代理
- 定时调度代理监控信息并把结果发送到微信/钉钉
- 在桌面界面上管理代理的技能与多通道消息

## 场景标签

`AI 助手` `工作流自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: **ClawX** bridges the gap between powerful AI agents and everyday users. Built on top of OpenClaw, it transforms co
> L47: Building AI agents shouldn't require mastering the command line. ClawX was designed with a simple philosophy: **pow
> L55: |Multiple AI providers|Unified provider configuration panel|

## 星数曲线

```mermaid
xychart-beta
    title "ValueCell-ai/ClawX 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7576 --> 7592
    line [7591, 7587, 7588, 7586, 7584, 7582, 7585, 7582, 7581, 7580, 7577, 7579, 7578, 7579, 7578, 7583, 7584, 7582, 7584, 7585, 7584]
```

2026-11-24 7,591 → 2026-12-23 7,584（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1766e1419f41` · [字段定义](../../DATASET.md)*
