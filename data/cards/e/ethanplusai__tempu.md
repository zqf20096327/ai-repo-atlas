# ethanplusai/tempu

⭐ 150 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ethanplusai/tempu) · [官网](https://www.tempu.app) · 个人维护

**macOS 编曲编辑器：用对话 agent 生成并编辑多轨乐曲**

面向 macOS 的开源 DAW/编曲编辑器，界面旁配有对话面板，可向本地 AI、Codex 或 Claude Code 请求声部草稿，并在钢琴卷帘中编辑；提供录音（含硬调谐处理器）、哼唱旋律估算、MIDI 键盘与打击垫录入、本地音频引擎渲染。语音听写在本机完成，仅文本发送给所选 agent。官方 Mac 安装包为 29 美元买断（Apple silicon、macOS 14+），MIT 源码保持免费；可与 Logic 交接会话。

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

- 对话面板请求声部并接收可接受/丢弃的乐谱编辑提案
- 本地音频引擎与录音面板：硬调谐、监听、count-in、24-bit WAV
- 哼唱转音符（约 30 秒）、MIDI 键盘/pad 录入与音色映射
- Studio Link 本地协议：agent 通过 studio_link.py 读取状态并提交 JSON 编辑

## 适用场景

- 哼一段旋律快速落成可编辑的多轨小样
- 在编曲会话中让 coding agent 写 bass line 再手动改
- 录人声并叠加硬调谐效果后在 Logic 中继续制作

## 场景标签

 · 领域:音乐/桌面工具

## 证据(README 行号)

> L3: **Make music with your own coding agent.** A Mac arrangement editor with a conversation beside it. Ask Local AI, Cod
> L62: On first launch, the walkthrough introduces Studio chat and checks the agents on your Mac. Press **⌘,** and choose 

## 星数曲线

```mermaid
xychart-beta
    title "ethanplusai/tempu 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 111 --> 153
    line [114, 128, 150]
```

2026-12-21 114 → 2026-12-23 150（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bc8ef88003e7` · [字段定义](../../DATASET.md)*
