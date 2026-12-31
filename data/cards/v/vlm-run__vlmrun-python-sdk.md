# vlm-run/vlmrun-python-sdk

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/vlm-run/vlmrun-python-sdk) · [官网](https://docs.vlm.run/sdk-reference/getting-started) · 组织维护

**VLM Run API 平台的官方 Python SDK 与 CLI**

为 VLM Run 云端 API 平台提供的官方 Python SDK：封装 REST 调用，提供实时视频流会话（每帧返回检测/分割/姿态/OCR/嵌入结果）、System One 类型化判定（单步读取、校准概率、不可越 schema）、OpenAI 兼容的 chat completions 端点，以及带 skills 的 CLI 聊天。按需可选安装 video/doc/realtime/typesafe 等扩展。使用需从 app.vlm.run 获取 API key，属于接入云端模型的客户端工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 API：摄像头/视频/流 URL 每帧返回回复，输出归一化框、点、多边形
- OpenAI 兼容 chat completions 端点与 `vlmrun chat` CLI（支持内联 SKILL.md 技能）
- System One 类型化判定：单步读取生成校准概率答案，支持 --gate 出口码
- websocket 会话传输（transport="ws"），单 socket 管道化多帧读取

## 适用场景

- 在 Python 项目中调用 VLM Run API 做图像/视频检测、OCR、转录
- 对视频逐帧做结构化判定并控制每秒帧数与并发成本
- 通过 Claude Code 插件安装 vlmrun CLI 技能
- 用 OpenAI 兼容接口接入 VLM Run 的视觉语言模型

## 场景标签

`OCR` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: The VLM Run Python SDK is the official Python SDK for VLM Run API platform, providing a convenient way to interact 
> L268: The VLM Run SDK provides OpenAI-compatible chat completions through the agent endpoint. This allows you to use the

## 星数曲线

```mermaid
xychart-beta
    title "vlm-run/vlmrun-python-sdk 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a064fd3d2bab` · [字段定义](../../DATASET.md)*
