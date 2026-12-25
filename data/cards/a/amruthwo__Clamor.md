# amruthwo/Clamor

⭐ 18 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/amruthwo/Clamor) · 个人维护

**把局域网闲置设备组网拼跑单机跑不动的 AI 模型**

Clamor 将家庭/办公室局域网内的闲置设备（PC、笔记本、迷你主机、手机）组成集群，把大语言模型的层切分到多台设备上按环形流水线推理，支持群聊/私聊/隐私聊天、模型目录测速与一键下载、QR 码/一次性口令入群、设备资源配额与角色权限管理。对外提供 OpenAI 兼容 API。README 明确提示速度受限于最慢设备与网络（每秒数词级），小型任务分发功能尚未实现。提供桌面/Android 应用与 clamor-node 命令行，源码构建需 Rust、CMake、C++ 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 模型按层切分多机，环形流水线推理，数据不出本地网络
- 提供 OpenAI 兼容 API，供编码助手/聊天应用/脚本接入
- muster 基准测量设备与网络速度，给出模型适配与预测速度
- 私有聊天模式下首尾层在本机运行，数据不离开设备

## 适用场景

- 把家里闲置的旧游戏本、迷你主机和手机组网跑大模型
- 局域网内多人共享一个聊天模型
- 不想上云、数据不出门的家庭私有 AI 部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: Clamor lets those machines team up. Start it on one computer, join the others with one command, and they work like
> L29: - **Chat with a model none of your devices could run alone**, in a group chat everyone in the swarm shares, or in
> L51: An AI language model is a stack of layers. Clamor cuts that stack into pieces sized to each machine's memory, so

## 星数曲线

```mermaid
xychart-beta
    title "amruthwo/Clamor 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-25"]
    y-axis "stars" 13 --> 19
    line [14, 15, 17, 18, 18]
```

2026-12-02 14 → 2026-12-25 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `d07c6e00807c` · [字段定义](../../DATASET.md)*
