# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 1,047 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini 网页/AI Studio 订阅变成本地编码 agent 的 Chrome 扩展**

基于 MCP SuperAssistant v0.7.3 的社区增强分支，以 Chrome 扩展 + 本地代理形式将 Gemini Web 与 Google AI Studio 聊天接入本地项目与 MCP 服务器，复用现有订阅额度而不产生额外 API 账单。机制上支持批量与并发工具调用（含 >60s 长调用）、阻断历史消息重放、Compact 指令与可选 RTK 输出压缩、工具卡片图片附件、简中/英文界面切换。预构建 .zip 无需 Git/pnpm 即可加载；源码构建需另行参考指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用 Gemini Web / AI Studio 订阅与免费额度，零额外 API 账单
- 多轮自动工具调用循环：批量并发、阻断历史重放、编辑时中止自动提交
- 零构建 .zip 安装，兼容任意标准 MCP 服务器，提供 Windows/macOS/Linux 启动脚本接入 WebCodex
- 工具结果图片自动附件（PNG/JPEG/WebP，≤4 MiB/图）与 RTK 终端输出压缩

## 适用场景

- 用现有 Gemini 订阅让 AI 直接读写本地代码、跑构建和测试
- 在 AI Studio Build/Apps 工作区中使用自动多轮工具循环
- 通过 WebCodex 把本地项目文件夹暴露为 MCP 工具供网页聊天调用
- 需要中英双语界面的 MCP 浏览器接入方案

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Turn your Google AI Studio and Gemini Web subscription into a hands-free local AI coding agent with zero API-billin
> L23: **MCP SuperAssistant G** is a community-enhanced Chrome extension (based on MCP SuperAssistant v0.7.3) that plugs a

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 1138
    line [129, 157, 210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892, 909, 945, 966, 981, 998, 1017, 1037, 1047]
```

2026-12-02 129 → 2026-12-24 1,047（+918）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f416660964c6` · [字段定义](../../DATASET.md)*
