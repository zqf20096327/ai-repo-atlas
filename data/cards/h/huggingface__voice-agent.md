# huggingface/voice-agent

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/voice-agent) · 组织维护

**桌面语音代理：用语音启动并管理后台编码代理任务**

本地运行的桌面语音代理，以像素吉祥物形式常驻桌面：语音指令可启动 Claude Code、Codex、OpenCode、Hermes 等编码 CLI 的后台任务，运行中可查询进度、查看只读终端、中途调整指令，任务结束语音通知。语音会话通过 OpenAI-Realtime 兼容的 HF-voice 端点（24 kHz PCM16）传输，音频 I/O 用 sounddevice 并内置 WebRTC 回声消除；支持文字输入、拖放文件、打断、自定义语音工具，任务工作区在 ~/.local/share/voice-agent/ 下，权限请求以 Allow/Deny 按钮确认。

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

- 语音启动/查询/转向/停止后台编码代理任务
- 自定义语音工具按 TOOLSKILL.md 由编码任务生成并即时加载
- OpenAI-Realtime 兼容端点客户端与 vendored WebRTC 回声消除
- macOS 上可路由到 Codex/Claude 桌面应用（实验性）

## 适用场景

- 边做其他事边用语音指挥编码代理干活
- 运行中口头询问任务进度或打开只读终端查看
- 让代理即时生成并加载新的语音工具

## 场景标签

`语音 Agent` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A local voice agent that starts and looks after coding agents (**Claude Code**, **Codex**, **OpenCode**, and **Herme
> L6: Talk to a small pixel mascot on your desktop: it launches coding jobs in the background, answers *"how is it going?"

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/voice-agent 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 34
    line [26, 28, 30, 31, 32, 33, 33]
```

2026-12-10 26 → 2027-01-02 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `15278e37589f` · [字段定义](../../DATASET.md)*
