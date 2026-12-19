# AlphaPhone/alpha

⭐ 28 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AlphaPhone/alpha) · [官网](https://alphaphone.dev) · 组织维护

**运行在安卓手机上的个人 AI Agent 操作系统**

Alpha 是由 Alpha Compute 构建的开源移动 agentic 操作系统：内置的 Ask Alpha 代理在本机运行，跨邮件、日历、地图、笔记、照片和文件执行操作，重要动作前需用户确认；代理、记忆与数据库均在设备本地，云账户提供模型推理、语音与 Gmail 服务。面向 Pixel 等安卓设备提供镜像安装，仓库还包含 Vibestack 工具链（Quint 规约、VibeLang shell、React 界面）及基于 elizaOS 包的开发环境，需 Node 26、pnpm、Dafny 与 openssl 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端运行的 AI 代理，跨邮件/日历/地图/笔记等应用执行操作，动作前询问用户
- 代理、记忆与数据库在本机运行，云账户仅提供模型推理、语音与 Gmail
- 基于 elizaOS 开源包构建代理与托管服务，提供 pnpm 开发/验证工作流
- 屏幕感知能力：描述可见控件并执行命名按压/填充操作

## 适用场景

- 在手机上用自然语言让代理代为处理邮件、日历与文件
- 需要动作前人工确认的设备端个人代理
- 基于 AOSP 定制带 AI 代理的安卓系统镜像

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: Alpha is a personal AI agent that lives on the phone itself. Tap **Ask
> L9: agent, its memory and its database run on the device; a cloud account
> L34: are the open-source elizaOS packages on

## 星数曲线

```mermaid
xychart-beta
    title "AlphaPhone/alpha 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 25 --> 29
    line [26, 28, 28]
```

2026-12-16 26 → 2026-12-19 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c285a105f150` · [字段定义](../../DATASET.md)*
