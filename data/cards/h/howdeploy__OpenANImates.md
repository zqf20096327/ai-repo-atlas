# howdeploy/OpenANImates

⭐ 23 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/howdeploy/OpenANImates) · 组织维护

**本地优先的开源 3D AI 陪伴引擎，桌面/CLI/Telegram 多端运行**

以 Rust 编写的本地优先 3D 陪伴引擎，含透明点击穿透桌面客户端、交互式 CLI、Telegram 网关与 Android 客户端。用户可自带 VRM/GLB 虚拟形象，接入本地或云端 LLM，伴侣通过 MCP 工具执行换装、手势、启动桌面应用等动作；核心机制包括实时布料/头发物理、OpenANI-1 神经动作模型（语音驱动 30fps 身体与 ARKit 面部动画，权重从 Hugging Face 下载）、流式 TTS/STT 与口型同步、跨端共享的持久个人记忆。需 Rust 工具链编译。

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

- VRM 0.x/1.0 与 GLB/glTF 2.0 渲染，多层布料/裙摆/头发物理模拟
- OpenANI-1 流匹配动作模型在 GPU 与 CPU 上实时运行（RTX 4060 约 2-3 ms/帧）
- OpenAI 兼容 HTTP(S)、DSH SDK 或 stdio 后端，内置 MCP 工具
- 流式 TTS/STT 与全双工 AEC3+VAD 对话，Desktop/CLI/Telegram 共享同一代理身份与记忆

## 适用场景

- 在桌面运行带物理动画的 3D AI 伴侣
- 通过 Telegram 与同一伴侣身份跨端对话
- 接入本地 LLM 实现无需云端的陪伴代理

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: **OpenANImates** is a local-first Rust 3D companion engine with a transparent click-through desktop client, an inte
> L27: - **OpenANI-1 neural motion** — real-time 30 fps body + 52-channel ARKit facial animation driven by speech audio, g

## 星数曲线

```mermaid
xychart-beta
    title "howdeploy/OpenANImates 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 24
    line [5, 7, 8, 10, 13, 15, 16, 18, 20, 22, 23, 23]
```

2026-12-07 5 → 2027-01-01 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c74f6c6efa42` · [字段定义](../../DATASET.md)*
