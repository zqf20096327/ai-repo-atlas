# datadrivenconstruction/OpenConstructionDesign

⭐ 223 · Rust · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**人机共用 144 工具的开源 CAD-BIM 编辑器**

用 Rust 编写、自带几何内核的 CAD-BIM 编辑器，项目为单个 SQLite 文件并记录完整修改历史。桌面、浏览器（WebAssembly）与命令行三种形态，支持 IFC 2X3/4/4.3 读写及 DWG/DXF 等格式导入。用户可手动编辑，或通过内置助手、MCP 服务器接入外部 agent、`ddc tool` CLI 调用同一套 144 个目录工具；所有写入先进入预览草稿，按 Apply 才生效为一步可撤销操作。编辑器自身不运行 AI 服务，需自配本地模型服务器或 chat-completions 兼容提供商，未配置时不发任何 AI 请求。当前格式与 API 仍可能变更，下载包未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 人手与 AI 调用同一套 144 个工具，无隐藏的第二通道
- 写入先预览后 Apply，每步修改可撤销并记录作者
- MCP 服务器仅监听 127.0.0.1:47621，带令牌签发与一键撤销
- IFC 2X3/4/4.3 读写，DWG/DXF 自研解码，支持 BCF/STEP/GLB 等格式

## 适用场景

- 建筑与机电设计在同一模型中建模并出图纸
- 通过 MCP 让外部 agent 按项目简报生成模型
- 从 ERP 项目简报生成模型并输出工程量估算包
- 离线环境下编辑 IFC/BIM 项目文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  An open-source CAD-BIM editor where you and your AI build the same model with the same tools.
> L27: OpenConstructionDesign is a CAD-BIM editor written in Rust, with its own geometry kernel and file
> L128: Every element is editable by hand and by AI through the same tools. The assistant in the editor,

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 239
    line [6, 62, 70, 72, 71, 73, 74, 85, 116, 125, 130, 138, 168, 201, 218]
```

2026-11-25 6 → 2026-12-12 218（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `79e166607da5` · [字段定义](../../DATASET.md)*
