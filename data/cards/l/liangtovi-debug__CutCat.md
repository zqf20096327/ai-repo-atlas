# liangtovi-debug/CutCat

⭐ 12 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/liangtovi-debug/CutCat) · 个人维护 · 中文 README

**面向视频创作者的免费本地桌面剪辑软件，内置剪辑 Agent 与 MCP 接口**

基于 Python 3.12 + PySide6 + FFmpeg 构建的本地非线性视频剪辑软件，提供达芬奇风格工程管理、多组大色轮调色、蒙版与空间抠像、剪映式竖屏/双屏布局、人像美颜、特效轨与嵌套复合片段等功能。AI 部分：内置剪辑 Agent 支持中文/英文自然语言多步剪辑并逐步撤销，内置 18 项剪辑工具的 JSON-RPC 2.0 MCP 服务端（HTTP 与 stdio），可供外部 AI 客户端接入。提供 Windows 安装包与源码运行两种方式，需系统安装 FFmpeg/ffprobe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置剪辑 Agent 支持自然语言多步剪辑，每步可 Ctrl+Z 撤销
- 内置 18 项剪辑工具的 MCP 服务端（127.0.0.1:18765/mcp + stdio）
- 多组大色轮、3D LUT、示波器等调色功能与 HDR (HLG/PQ) 素材兼容
- 支持 FCPXML / EDL / SRT 导出及 4K/8K 多编码格式

## 适用场景

- 在本地离线环境下剪辑并导出竖屏短视频
- 通过自然语言对话让内置 Agent 执行多步剪辑操作
- 在 Claude Desktop / Cursor 等客户端中通过 MCP 远程操控剪辑工程
- 对 HLG/PQ HDR 拍摄素材进行调色与导出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: **CutCat（剪辑猫）** 是一款完全免费、纯本地运行的专业桌面非线性视频剪辑软件，基于 **Python 3.12 + PySide6 原生桌面框架 + FFmpeg 高精度渲染引擎** 构建：
> L22: - **无水印、无会员墙、无强制云端上传**：所有工程、素材、预览与导出 100% 在本机完成，保护创作者隐私。
> L32: |🤖 **内置 Agent + 标准 MCP**|**「本地 AI」内置剪辑 Agent** 与顶部 **「AI剪片」** 共用引擎，支持自然语言多步剪辑与单步 `Ctrl+Z` 撤销；内置 **18 项剪辑工具的 JSON-RP

## 星数曲线

```mermaid
xychart-beta
    title "liangtovi-debug/CutCat 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 4, 5, 6, 7, 10, 12, 12]
```

2026-12-17 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `faa60d7f661c` · [字段定义](../../DATASET.md)*
