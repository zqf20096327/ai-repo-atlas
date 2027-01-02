# uviapp/uvi

⭐ 139 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/uviapp/uvi) · [官网](https://uviapp.ai) · 个人维护

**开源桌面 3D 头像 AI 语音伴侣，支持语音对话与长期记忆**

基于 Electron/TypeScript 的桌面 AI 伴侣应用：通过语音或文本对话，头像以桌面宠物形式显示在主窗口旁，支持 VRM 模型导入、口型同步与 OpenANI-1 ONNX 本地生成肢体动作。每个伴侣可配置独立指令、记忆、历史与声音；语音识别、对话与语音合成的 provider 可分别切换本地模型或云 API。支持技能、定时任务与 MCP 服务器连接，文件访问前需在设置中授权。动画包因第三方素材许可未随仓库发布，但应用可不依赖其构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRM 头像导入，口型同步 + OpenANI-1 本地 ONNX 生成手势
- 语音识别/对话/语音合成的 provider 可独立混搭本地与云模型
- Profiles 与长期记忆：独立指令、记忆、历史与声音
- 支持技能、定时任务与 MCP 服务器接入

## 适用场景

- 在桌面上养一个可语音对话的 3D 虚拟伴侣
- 用本地模型运行 AI 伴侣而不依赖云端
- 让伴侣接入 Google Calendar、Spotify 等已有服务
- 导入自己的 VRM 模型定制外观与性格

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Open-source AI voice companion with a 3D avatar that lives on your desktop**
> L14: Uvi is a personal AI companion you can chat with by voice or text. You can shape
> L30: - **Your choice of providers.** Mix local and cloud models for speech recognition,

## 星数曲线

```mermaid
xychart-beta
    title "uviapp/uvi 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 65
    line [10, 60, 60]
```

2026-12-31 10 → 2027-01-02 60（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6242cc06da9c` · [字段定义](../../DATASET.md)*
