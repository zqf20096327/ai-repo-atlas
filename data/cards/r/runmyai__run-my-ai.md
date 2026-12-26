# runmyai/run-my-ai

⭐ 92 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/runmyai/run-my-ai) · [官网](https://runmyai.org) · 组织维护

**本地桌面 AI 应用：下载模型即可离线聊天与托管**

Run My AI 是一个桌面应用（Windows/Windows ARM/Linux/Linux ARM，Flutter 构建），内置模型商店、TokenWing 推理引擎与自动调优器。TokenWing 将模型大部分权重保存在 SSD 上，在需要时把路由到的专家流式载入内存，使模型文件大于内存也能运行。应用提供聊天（支持图片与文档输入）、基于 Pi 的 agentic harness、localhost/Wi-Fi/互联网托管，以及按本机硬件自动选择引擎配置的 autotuner。macOS 支持在计划中。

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

- TokenWing 引擎将模型保留在 SSD 并流式加载专家，运行大于内存的模型
- 内置模型商店与 autotuner，按 PC 配置自动选择引擎与设置
- 聊天支持图片、文档等文件输入
- 可将本地模型托管到 localhost/Wi-Fi/互联网供其他应用与设备使用

## 适用场景

- 在笔记本上离线运行大参数本地模型
- 与本地模型进行带文件输入的对话
- 把本地模型暴露为服务供自己的应用调用

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: Run My AI is a simple desktop app that aims to give you the best local AI experience. It's easy to use, fast and ni
> L28: Inside is TokenWing, the inference engine we built. It keeps a large part of the model on your SSD, and streams the
> L34: - **Harness.** Agentic work, right in the app. Based on Pi.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `00631f583c28` · [字段定义](../../DATASET.md)*
