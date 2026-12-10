# roycruse/Homeassistant-Antigravity-Live

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/roycruse/Homeassistant-Antigravity-Live) · [官网](https://github.com/roycruse/Homeassistant-Antigravity-Live) · 个人维护

**给 Home Assistant 用户的 Gemini 实时语音/视觉对话与服务器工程代理桥**

Home Assistant 自定义集成（HACS 可装），把手机或浏览器 PWA 变成与 Gemini Multimodal Live 的双向低延迟语音/视觉通话；内置 4 个工具：实体状态查询、SQLite 历史记录查询、设备服务调用、以及经由 Antigravity CLI（agy）的本地工程代理，可读取日志、检查 YAML/SQLite、编辑文件并直接在服务器上执行修复。要求 Home Assistant OS 2025.1+、HTTPS 访问、Google 账号与 Gemini API Key；安装通过 Terminal & SSH 插件运行桥接安装脚本，再经 HACS 或 git clone 部署集成。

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

- 16 kHz PCM 麦克风流与 24 kHz 回复经 WebSocket 直连 Gemini Live，30 种语音与多语言/口音选择
- 内置 4 个实时工具：实体查询、SQLite 活动查询、服务调用、ask_antigravity 工程代理
- 1 fps 手机摄像头直播与截图/照片/YAML/日志上传，供 Gemini Live 与 Antigravity 检视
- 可安装的回声防护移动 PWA，并作为标准 ConversationEntity 接入 HA Assist 流水线

## 适用场景

- 对 Home Assistant 语音提问家电状态并控制设备
- 让 AI 读取服务器日志排查 Zigbee 传感器掉线等工程问题
- 上传接线照片让模型检视并生成自动化配置

## 场景标签

`语音 Agent` `多模态` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **Real-time voice, live camera, and full AI engineering control for Home Assistant.**
> L10: Home Assistant Antigravity Live turns your phone or browser into a live, low-latency, two-way voice & vision call w
> L21:  - `ask_antigravity` — Full local engineering agent via `agy` CLI with 30-minute rolling conversation continuity an

## 星数曲线

```mermaid
xychart-beta
    title "roycruse/Homeassistant-Antigravity-Live 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `cf2b369f898c` · [字段定义](../../DATASET.md)*
