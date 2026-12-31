# Open-Ultron/OpenUltron

⭐ 37 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Open-Ultron/OpenUltron) · [官网](https://github.com/Open-Ultron/OpenUltron/releases/download/ultron-v1.1.0/OpenUltron-v1.1.0.zip) · 个人维护

**本地优先的声纹锁定桌面语音 AI 助手，带 WebGL2 HUD**

基于 Stanford OpenJarvis 的桌面语音伴侣：首次启动录制三段短语生成声纹嵌入存于 ~/.openjarvis，非注册人声（电视/媒体播放）不触发命令；离线唤醒词检测搭配 faster-whisper 转写，音量、亮度、媒体控制与应用启动走约 0.1 秒本地快速路径。LLM 路由先走 NVIDIA Nemotron 与 OpenRouter 免费额度，失败自动切换本地 Ollama 模型；服务端、OmniRoute、Ollama 均绑定 localhost，含敏感信息遮蔽与语音确认门。提供 openultron_core 运行模块可经 python -m 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声纹注册与说话人验证门控，防止电视/媒体声误触发
- 离线唤醒词检测 + faster-whisper 转写 + ~0.1s 本地快速路径
- Nemotron/OpenRouter 免费额度优先、自动切换本地 Ollama 回退
- WebGL2 粒子云 HUD，含监听涟漪/思考/工具环/语音脉冲状态

## 适用场景

- 搭建只响应自己声音的本地桌面语音助手
- 低网络依赖环境下用本地模型兜底的语音交互
- 用 HUD 可视化观察助手监听/思考/回复状态

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Desktop voice companion powered by Stanford OpenJarvis with an offline wake-word detector, speaker-verified micropho
> L9: On first launch, Ultron enrolls three short spoken phrases into a local speaker embedding stored under `~/.openjarvi

## 星数曲线

```mermaid
xychart-beta
    title "Open-Ultron/OpenUltron 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 40
    line [3, 5, 6, 7, 8, 14, 13, 17, 19, 25, 37, 37]
```

2026-12-18 3 → 2026-12-31 37（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c006ff92ad46` · [字段定义](../../DATASET.md)*
