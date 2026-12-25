# hatchlight/hatchlight

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hatchlight/hatchlight) · [官网](https://hatchlight.app/) · 组织维护

**本地 GPU 或自有 API key 并行对比多个 AI 画图/视频模型**

Hatchlight 是一个生成图像与视频的应用，提供桌面端、CLI、Docker 服务器与 MCP server 四种形态。一次提示词并行发送给多个模型并排展示耗时与费用；支持本地模型（按显卡内存自动选版本下载运行）与云端服务（用户自有 key 直连）；内置聊天助手可代为选模型、写提示词、生成图像并保持角色一致性；支持 LoRA 加载与 SDXL LoRA 训练、图生图、遮罩重绘、放大；提供画廊与多语言界面。MIT 许可，无遥测，数据留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次提示词并排对比多个模型，显示耗时与费用，可按偏好排名
- 本地运行：自动检测显卡并下载适配版本，下载后可离线使用
- MCP server 与 OpenAI/AUTOMATIC1111 兼容 API，供 Claude Code、Open WebUI 等接入
- 支持 LoRA 加载、SDXL LoRA 本地训练与角色一致性检查

## 适用场景

- 在自己的显卡上离线生成图片和视频
- 并排对比不同模型在相同提示词下的效果、速度与费用
- 让 AI agent 通过 MCP 调用本地图像模型
- 自建家庭/小团队图像生成服务器

## 场景标签

`图像生成` `视频生成` `微调` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L18: Make pictures and videos with many AI models, side by side. Run them on your
> L47: **Models on your computer.** Picture and video models from the catalog, many
> L181: The same program makes pictures from the command line, and lets agents that

## 星数曲线

```mermaid
xychart-beta
    title "hatchlight/hatchlight 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-25"]
    y-axis "stars" 7 --> 25
    line [8, 10, 12, 15, 17, 20, 22, 23, 24, 23, 23]
```

2026-11-26 8 → 2026-12-25 23（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3e25473125fc` · [字段定义](../../DATASET.md)*
