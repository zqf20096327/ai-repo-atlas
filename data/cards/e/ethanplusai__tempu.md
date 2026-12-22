# ethanplusai/tempu

⭐ 128 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ethanplusai/tempu) · [官网](https://www.tempu.app) · 个人维护

**macOS 开源 DAW：用编程 Agent 对话式编曲与录音**

面向 macOS 的开源编曲工作站，含本地音频引擎、16 小节时间线、钢琴卷帘与多轨编辑；通过 Studio chat 调用本机的 Codex、Claude Code 或 Ollama 本地 Agent 生成与修改音轨。提供语音听写（设备端识别）、⌘R 录音与硬调谐、哼唱旋律估计转 MIDI、CoreMIDI 键盘演奏录制，以及 Studio Link 协议让外部 Agent 读取快照并提交 JSON 编辑提案。MIT 源码免费，官方签名 Mac 安装包为 29 美元一次性购买。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Studio chat 调用本机 Codex / Claude Code / Ollama Agent 提出乐谱编辑
- 设备端语音听写与哼唱旋律估计（约 30 秒上限）
- 本地音频引擎：录音、硬调谐、Voice FX、Apple Loops 检索
- Studio Link 本地协议：Agent 经 studio_link.py state/propose 交互

## 适用场景

- 用哼唱或 MIDI 键盘快速录下旋律并生成可编辑多轨
- 通过对话让 Agent 补写贝斯、钢琴段落并逐条审阅保留
- 把编好的会话导出到 Logic 继续制作

## 场景标签

 · 领域:音乐/创意工具

## 证据(README 行号)

> L3: **Make music with your own coding agent.** A Mac arrangement editor with a conversation beside it. Ask Local AI, Cod
> L62: On first launch, the walkthrough introduces Studio chat and checks the agents on your Mac. Press **⌘,** for Setting

## 星数曲线

```mermaid
xychart-beta
    title "ethanplusai/tempu 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 113 --> 129
    line [114, 128]
```

2026-12-21 114 → 2026-12-22 128（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c93a97f0df95` · [字段定义](../../DATASET.md)*
