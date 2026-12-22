# remimikalsen/ollama_vision

⭐ 22 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/remimikalsen/ollama_vision) · 个人维护

**Home Assistant 集成：用本地 Ollama 视觉模型分析图像**

一个 Home Assistant（HACS）集成，通过本地 Ollama 服务器调用视觉模型分析图像，可从 HTTP/HTTPS 外部图片、Frigate、Google Nest 门铃或本地文件读取图像源；可选地调用第二个文本模型润色描述（如生成调侃式开场白）。分析结果写入动态创建的传感器并触发事件，供自动化使用。安装需通过 HACS 添加自定义仓库，要求已运行可访问的 Ollama 服务器与视觉模型。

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

- 支持连接一个或多个 Ollama 服务器及多个可配置实例
- 可自定义提示词分析图像，动态创建/更新传感器并触发事件
- 可选第二文本模型增强描述，支持 Qwen3 等推理模型的 think 开关
- 提供 Frigate 与 Google Nest 门铃的自动化示例

## 适用场景

- 让本地 LLM 描述安防摄像头画面并推送到手机
- 在 Home Assistant 自动化中用图像描述做下游触发
- 为门铃抓拍的人物生成个性化介绍文本
- 自定义提示词让视觉模型执行车牌识别等特定任务

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: This integration enables you to analyze images using a local Ollama server running a vision-enabled LLM. Optionally,
> L22:  - You must have access to a vision-enabled model running on an Ollama server.

## 星数曲线

```mermaid
xychart-beta
    title "remimikalsen/ollama_vision 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-17", "2026-12-21", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e368b11d379b` · [字段定义](../../DATASET.md)*
