# huggingface/voice-agent

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/voice-agent) · 组织维护

**桌面像素吉祥物语音助手，语音启动和管理编程代理任务**

在桌面运行一个像素吉祥物，通过语音与之交互：启动并托管后台编程代理任务（Claude Code、Codex、OpenCode、Hermes），运行中可查询进度、查看只读实时终端、中途语音改向任务，任务完成时语音通知。语音会话连接 OpenAI-Realtime 兼容的 HF-voice 托管端点（24 kHz PCM16），音频 I/O 使用 sounddevice 并内置 WebRTC 回声消除。支持语音/文本/拖拽文件输入，可动态创建本地语音工具。需要 uv、Hugging Face 账号及至少一个已登录的编程 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音控制后台编程代理任务：启动、查询、改向、停止
- 自动权限审查模式运行 Claude Code/Codex/OpenCode，气泡内 Allow/Deny 按钮
- 按 TOOLSKILL.md 动态创建本地语音工具，任务完成即加载（无沙箱运行）
- macOS 可路由到 Codex/Claude 桌面应用并语音简报近期聊天

## 适用场景

- 边做其他事边用语音派发和跟进编程任务
- 后台跑代理时口头询问进度或查看实时终端
- 让代理在运行中被语音改向（如换暗色主题）

## 场景标签

`语音 Agent` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A local voice agent that starts and looks after coding agents (**Claude Code**, **Codex**, **OpenCode**, and **Herme
> L6: Talk to a small pixel mascot on your desktop: it launches coding jobs in the background, answers *"how is it going?"
> L72: |`src/voice_agent/realtime.py`|Client for the OpenAI-Realtime-compatible HF-voice endpoint (24 kHz PCM16 mono).|

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/voice-agent 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 25 --> 33
    line [26, 28, 30, 31, 32, 32]
```

2026-12-10 26 → 2026-12-18 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `82f51446384a` · [字段定义](../../DATASET.md)*
