# uviapp/uvi

⭐ 60 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/uviapp/uvi) · [官网](https://uviapp.ai) · 组织维护

**桌面 3D 虚拟 AI 伴侣：语音对话、长期记忆与自定义 VRM 形象**

基于 Electron + TypeScript 的开源桌面 AI 伴侣应用，用户可通过语音或文本与其对话，自定义人格指令、记忆与对话历史。支持导入 VRM 头像，本地同步口型并经 OpenANI-1 ONNX 从音频生成手势。语音识别、对话与语音合成的各环节可独立选择本地或云端模型；可添加技能、定时任务与 MCP 服务器。安装包覆盖 macOS/Windows/Linux，也可从源码构建（需 Node.js 24.x 及平台原生工具链）。动画包因第三方素材许可未放入公开仓库。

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

- 语音+文本对话，支持持续聆听与按住说话（PTT）两种模式
- 导入 VRM 头像，口型同步并经 OpenANI-1 从音频生成本地手势
- 语音识别/对话/语音合成三环节可独立切换本地或云端模型
- 支持技能、定时任务与 MCP 服务器接入，含文件访问安全确认

## 适用场景

- 在桌面上养一个可语音交流的 3D AI 伴侣
- 自定义伴侣人格并让它记住跨会话的偏好
- 通过 MCP/技能把伴侣接入日历、Spotify 等已有服务

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: Uvi is a personal AI companion you can chat with by voice or text. You can shape
> L25: - **Your own avatar.** Import a VRM model. Uvi syncs lip movements to speech,
> L30: - **Your choice of providers.** Mix local and cloud models for speech recognition,

## 星数曲线

```mermaid
xychart-beta
    title "uviapp/uvi 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 65
    line [10, 60]
```

2026-12-31 10 → 2027-01-01 60（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b815603f9659` · [字段定义](../../DATASET.md)*
