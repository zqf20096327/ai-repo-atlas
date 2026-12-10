# kabilankb/ros2-inkling

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/kabilankb/ros2-inkling) · [官网](https://kabilankb.github.io/ros2-inkling/) · 个人维护

**本地编码 agent：自动编写、构建并测试 ROS 2 包与节点**

用户描述一个 ROS 2 包，agent 从 6,190 个官方示例、文档与教程（含 Nav2、MoveIt 2、ros2_control）中检索参考，写入包文件，在对应发行版（Humble/Jazzy/Kilted/Lyrical）的 Docker 镜像中用 colcon 构建，启动所有节点与 launch 文件并测试行为直至通过。模型为本地微调的 Inkling 2 Mini，经 vLLM 服务，支持 OpenCode 与 Claude Code 两种 agent 前端，含 LoRA 微调流程与 20 任务基准测试。要求带 NVIDIA GPU、Docker 与 NVIDIA container runtime 的机器，模型权重约 20 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Humble/Jazzy/Kilted/Lyrical 四个 ROS 2 发行版，各自带参考索引与构建镜像
- 基于 6,190 个官方包/文件/教程的检索索引而非模型记忆
- ros2check 自检：colcon 构建、节点可见性、节点与 launch 文件启动
- 附 LoRA 微调流程与带隐藏行为检查的 20 任务基准

## 适用场景

- 让 agent 替我写出并验证一个 ROS 2 功能包
- 在离线/本地 GPU 环境下开发 ROS 2 节点
- 针对自己机器人的场景微调一个 ROS 2 编码模型

## 场景标签

`编码 Agent` `RAG` `微调` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: **A local coding agent that writes, builds and tests ROS 2 packages and nodes.**
> L13: You describe a package; the agent looks up official examples for your ROS 2 distro, writes the package, builds it i
> L15: Everything runs on your own GPU with Inkling 2 Mini on vLLM.
> L36: - **Your choice of agent**: OpenCode (`ros2agent`) or Claude Code (`ros2claude`), both on the local model. No cloud

## 星数曲线

```mermaid
xychart-beta
    title "kabilankb/ros2-inkling 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 4 --> 15
    line [5, 8, 11, 12, 13, 14, 14]
```

2026-11-30 5 → 2026-12-10 14（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `ef3a3b443163` · [字段定义](../../DATASET.md)*
