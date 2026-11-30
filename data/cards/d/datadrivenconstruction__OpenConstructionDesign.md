# datadrivenconstruction/OpenConstructionDesign

⭐ 73 · Rust · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**给建筑师/工程师的 Rust CAD-BIM 编辑器，可用 AI 驱动建模**

用 Rust 编写的 CAD-BIM 编辑器，自带几何内核，支持 IFC2X3/4/4.3 导入导出，读取 .dwg/.dxf，导出 glTF/STEP/PDF 等格式。用户可在内置聊天中用自然语言描述、经 MCP 或 JSON brief 驱动建模，AI 提案先以高亮预览呈现，按 Apply 后才写入模型；也可手工编辑、Lua 脚本或 headless CLI 操作。模型存为本机 SQLite 文件，可完全离线运行。云模型需自带 key，本地模型经 Ollama 运行。提供 Windows/Linux 安装包、浏览器版与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- AI 提案经预览+Apply 确认后才修改模型，含撤销/历史
- 支持 OpenAI 风格与 Anthropic 风格接口及 MCP，不绑定厂商
- IFC 全链路导入导出，自研几何内核与 B-rep/CSG/NURBS
- JSON brief 或 Lua 脚本一键生成整栋建筑，headless ddc CLI

## 适用场景

- 用自然语言描述改动，预览确认后生成墙体、房间、门窗
- 从 JSON brief 生成整栋住宅并导出 IFC4
- 打开与编辑 IFC/DWG/DXF 模型并出图纸
- 通过 MCP 让外部 AI 客户端驱动编辑器建模

## 场景标签

 · 领域:工程/建筑 CAD-BIM

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that your AI can drive.
> L61: OpenConstructionDesign is a CAD-BIM editor written in Rust, with its own geometry kernel and file
> L263: The editor runs no AI service of its own and is not tied to a vendor. It speaks OpenAI-style chat

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 0 --> 79
    line [6, 62, 70, 72, 71, 73]
```

2026-11-25 6 → 2026-11-30 73（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `89f7241065ff` · [字段定义](../../DATASET.md)*
