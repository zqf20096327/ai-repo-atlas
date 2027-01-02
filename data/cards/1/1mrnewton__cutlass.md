# 1mrnewton/cutlass

⭐ 155 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/1mrnewton/cutlass) · [官网](https://cutlass.sh) · 个人维护

**跨平台开源时间线视频编辑器，内置可对话的 AI 助手**

以 Rust 编写的时间线视频编辑器，覆盖剪辑、变速关键帧、调色（LUT/HSL/曲线）、294 种特效与 229 种转场、文字/贴纸/跟踪、设备端画面与语音处理、多格式导出。编解码器为本仓库自研 Rust 代码，不捆绑 FFmpeg。AI 部分：助手以自然语言在时间线上执行编辑（本地模型运行时或自带 key 的云端模型），支持字幕生成、MCP 服务器接入与外部 agent 驱动。未实现的功能在界面中标注 Later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自研 Rust 编解码器，支持 H.264/HEVC/AV1/ProRes 等，不捆绑 FFmpeg
- AI 助手用自然语言在时间线上编辑，每次变更为一步可撤销操作
- 助手默认连接本地模型运行时（Ollama/llama.cpp server/LM Studio）
- 提供 `cutlass mcp`，使 Claude 等 MCP 客户端可列示与编辑项目

## 适用场景

- 在桌面或手机上剪辑并导出多格式视频
- 用自然语言描述剪辑意图，由助手在时间线上生成后再手动调整
- 设备端离线生成字幕并翻译导出 SRT
- 通过 MCP 让外部 agent 批量操作视频项目

## 场景标签

 · 领域:视频编辑/创作工具

## 证据(README 行号)

> L5:  A free, open-source video editor with an assistant you can talk to.
> L23: Cutlass is a timeline video editor. Bring in footage, sound and pictures, cut them on tracks, add text, effects and
> L79: - **It runs on your machine.** By default the assistant talks to a model runner on your own computer, such as Ollam

## 星数曲线

```mermaid
xychart-beta
    title "1mrnewton/cutlass 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 81 --> 161
    line [87, 88, 89, 91, 94, 95, 96, 98, 100, 102, 103, 105, 107, 108, 110, 112, 116, 117, 121, 126, 131, 139, 153, 155, 155]
```

2026-12-03 87 → 2027-01-02 155（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cc51d5ae64bb` · [字段定义](../../DATASET.md)*
