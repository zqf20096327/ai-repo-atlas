# fswolf/luna-local-agent

⭐ 31 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/fswolf/luna-local-agent) · [官网](https://github.com/fswolf/luna-local-agent/wiki) · 个人维护

**全本地多模型 AI 伴侣/管家 agent：语音、记忆与工具执行**

由多个本地模型协作构成的常驻状态 agent：主聊天模型生成回复并选择工具，较小的模型分别负责语音识别、合成、图像与语义检索。harness 在会话间维护事实、笔记、教训、心情值与家庭成员身份；工具覆盖文件、命令、邮件、智能家居（Home Assistant）与 MCP 服务器，均需逐项批准。提供桌面应用、Web UI 与终端三种运行方式，安装器按显卡挑选模型。默认人格为猫娘，可切换为助手等预设。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型分工：语音、视觉、TTS、语义检索与相关性排序各由独立本地模型处理
- token 级概率、scratchpad 与实时监控的可解释查看
- SQLite 长期记忆、心情值系统与按人区分的记忆
- MCP 生态作为工具接入（OBS、Home Assistant、ComfyUI 等）

## 适用场景

- 在家庭网络中搭建全本地语音助手，接入智能家居设备
- 需要每步工具调用经人工批准的桌面 agent
- 作为可换人格的 Live2D/VRM 虚拟形象直播伴侣
- 完全离线环境下运行带记忆与日程管理的个人助理

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L14: **A persistent-state agent manager, with heavy tooling, research and
> L18: Luna isn't one model. A chat model generates the replies and picks the
> L91: Everything runs locally. No cloud APIs required.

## 星数曲线

```mermaid
xychart-beta
    title "fswolf/luna-local-agent 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-23"]
    y-axis "stars" 20 --> 32
    line [21, 23, 27, 30, 31, 31]
```

2026-11-24 21 → 2026-12-23 31（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8ff62cd94743` · [字段定义](../../DATASET.md)*
