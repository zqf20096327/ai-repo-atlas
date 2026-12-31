# sungwsx/photostudio

⭐ 5 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sungwsx/photostudio) · [官网](https://github.com/sungwsx/photostudio/releases/latest) · 个人维护 · 中文 README

**本地离线中文优先的 Photoshop 风格图像编辑器，可被 Agent 调用**

用 Electron + 原生 HTML/CSS/JS 编写的桌面图像编辑器，提供图层、选区、画笔、文字、形状、调整、40 步历史等画布能力，支持 PSD 导入导出与 .pstudio 项目格式。同一套能力以 55 个 photo_* 工具通过 stdio / 本机 loopback HTTP 的 MCP server 暴露给豆包、Claude Desktop、Cursor 等 Agent 客户端；另含内置 AI 助手（需本机 Magpie 网关）、离线 OCR、主体选择、AI 选最佳照片、25 款滤镜与 .psrecipe 批处理 CLI。提供 macOS/Windows x64 安装包或 Node.js ≥22.12 从源码运行；MCP 模式无内嵌模型、不联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 55 个 MCP 工具（stdio + loopback HTTP），Agent 可打开/编辑/验证/导出本地图片
- photo_snapshot/photo_assert/photo_diff 可验证编辑，断言失败自动回滚
- 离线 OCR（chi_sim+eng）识别改字打码、主体选择与背景移除/替换
- AI 选最佳照片：2–30 张本地六项评分，可选本机 Magpie 精排并离线降级

## 适用场景

- 在豆包/Claude Desktop 等客户端对话中直接编辑本地图片
- 批量处理 100 张电商主图、公众号封面、水印、证件照换底
- 连拍照片中本地筛选并保留最佳一张
- 离线给截图隐私打码或替换画面文字

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L12: PhotoStudio 是一个用 **Electron + 原生 HTML / CSS / JavaScript** 写的 Photoshop 风格图像编辑器：有真实的图层、选区、画笔、文字、形状、调整和历史记录；同时把同一套画布
> L14: > 不是 Photoshop 的替代品，也不是图像生成器——它是一个**本地优先、可被 Agent 操作的图像工作台**。
> L22: - **Agent 原生。** `--mcp` 启动 stdio MCP server，**55 个 `photo_*` 工具**；另有 `--mcp-http` 本机 loopback Streamable HTTP。工具调用真

## 星数曲线

```mermaid
xychart-beta
    title "sungwsx/photostudio 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-27 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `108e7e944b77` · [字段定义](../../DATASET.md)*
