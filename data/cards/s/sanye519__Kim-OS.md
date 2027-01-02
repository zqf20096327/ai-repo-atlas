# sanye519/Kim-OS

⭐ 6 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sanye519/Kim-OS) · 个人维护 · 中文 README

**挂载在模型 CLI 之上的个人 AI 工作台，整合对话与日常流程**

Kim OS 是一套挂载在本地模型厂商 CLI（Antigravity CLI、Kimi Code CLI）之上的交互工作台，本身不提供模型服务，通过本机已安装的 CLI 使用用户自己的账号额度或 API Key。功能覆盖双内核自动分流、对话过程折叠与阶段性汇报、收藏夹摘录、在线编辑 Word/Excel、内嵌 Gemini 网页与 Google Flow、Gitee 云同步、插件与技能管理。数据默认存本机 data/ 目录。Windows 为主力实测环境，macOS 已适配未真机手测，Linux 支持部分功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双内核自动分流：反重力模型走 Antigravity CLI，第三方模型走 Kimi Code CLI
- 工作过程自动折叠与长任务阶段性汇报时间线
- 收藏夹支持划词摘录、贴图与跨电脑 Gitee 同步
- 内嵌 Gemini 网页版与 Google Flow 并可由 AI 后台调用

## 适用场景

- 在一个工作台里切换多家模型供应商而不换窗口
- 长任务运行中收拢过程噪音并接收阶段汇报
- 用手机浏览器远程访问家里电脑上的工作台
- 划词摘录、贴图速记并批量填回输入框

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Kim OS 不是市面上那种只给反重力 CLI 或 Kimi Code CLI 加点小功能的二创插件。更准确地说，它是一套**可以挂载在任意 CLI 之上的操作交互与沉浸式体验工作台**——只要厂商提供标准 CLI，理论上它都可以
> L35: > **先说清楚定位（重要）**：Kim OS 是一套**挂载在本地 CLI 之上的交互工作台**，**本身不提供模型服务，也不能直接使用任何平台的订阅额度**。你必须先在自己电脑上安装并登录至少一个模型厂商的底层 CLI（比如 
> L106: |双内核自动分流|反重力模型走 Antigravity CLI，第三方供应商模型走 Kimi Code CLI，随时切模型不用换窗口，历史对话自动接着聊。|

## 星数曲线

```mermaid
xychart-beta
    title "sanye519/Kim-OS 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3d4dc34e7f07` · [字段定义](../../DATASET.md)*
