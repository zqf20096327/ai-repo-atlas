# runmyai/run-my-ai

⭐ 93 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/runmyai/run-my-ai) · [官网](https://runmyai.org) · 组织维护

**本地运行大模型的桌面聊天应用，含模型商店与托管**

基于 Flutter 的桌面应用，内置 TokenWing 推理引擎：将模型大部分权重留在 SSD，在专家路由需要前流式载入内存，使 MoE 模型无需完整装入内存即可运行。应用提供聊天（支持图片与文档输入）、基于 Pi 的 agentic harness、模型商店、按机器配置自选参数的 autotuner，以及 localhost/Wi-Fi/互联网托管。支持 Windows、Windows ARM 与 Linux，macOS 尚未支持。MIT 许可，名称与标志不随 fork 授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TokenWing 引擎支持运行超出内存容量的 MoE 模型（SSD 常驻 + 专家按需流式载入）
- autotuner 检测本机配置并自动选择引擎构建与参数
- 模型商店集中提供模型与 skills
- 支持将本地模型托管到 localhost、Wi-Fi 或互联网供其他设备/应用调用

## 适用场景

- 离线隐私环境下在桌面与本地模型聊天
- 在低内存笔记本上运行大参数量 MoE 模型
- 将本地模型作为 API 托管给自己的应用或其他设备

## 场景标签

`聊天机器人` `AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L20: Run My AI is a simple desktop app that aims to give you the best local AI experience. It's easy to use, fast and ni
> L28: Inside is TokenWing, the inference engine we built. It keeps a large part of the model on your SSD, and streams the
> L33: - **Chat.** Ask anything, and add images, documents and other files.

## 星数曲线

```mermaid
xychart-beta
    title "runmyai/run-my-ai 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 91 --> 94
    line [92, 93, 93]
```

2026-12-26 92 → 2027-01-02 93（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `da2c628071fb` · [字段定义](../../DATASET.md)*
