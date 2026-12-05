# datadrivenconstruction/OpenConstructionDesign

⭐ 125 · Rust · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**开源 CAD-BIM 编辑器：AI 生成建筑模型草稿，IFC 进出，MCP 可驱动**

Rust 编写的开源 CAD-BIM 编辑器，自带几何内核与文件读取器。用户通过内置聊天、MCP 或 JSON brief 描述建筑，编辑器生成墙体、房间、门窗、楼梯与机电管线的高亮预览，按下 Apply 前模型不变；模型与完整变更历史存于本地单个 SQLite 文件，IFC 可进可出。云模型自带 key（存于系统凭据存储），本地模型经 Ollama 运行，支持完全离线。提供 Windows/Linux/macOS 安装包、浏览器在线版、ddc CLI 与沙箱 Lua 脚本。注：项目文件格式与 API 仍可能在版本间变化。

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

- JSON brief/Lua 脚本一键生成整栋建筑，Apply 确认后写入，整体一个撤销步骤
- IFC2X3/4/4.3 导入导出；读取 DWG/DXF；导出 glTF/STEP/STL/OBJ/3MF/BCF
- OpenAI/Anthropic 风格接口与 MCP，本地模型走 Ollama，无绑定厂商
- 与 OpenConstructionERP 联动：模型元素与工程量直通估算/4D/采购

## 适用场景

- 建筑与机电设计人员在本地离线编辑器中生成和修改 BIM 模型
- 用简短 brief 生成住宅、场馆、塔楼等方案预览再手工细化
- 通过 MCP 让外部 AI 客户端驱动模型编辑
- 基于模型出图、做碰撞检测与规则检查，并对接 ERP 更新估算

## 场景标签

 · 领域:建筑工程/设计软件

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that your AI can drive.
> L61: OpenConstructionDesign is a CAD-BIM editor written in Rust, with its own geometry kernel and file
> L63: produces real walls, rooms, doors, stairs and building services as a highlighted preview, and
> L263: The editor runs no AI service of its own and is not tied to a vendor. It speaks OpenAI-style chat

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 136
    line [6, 62, 70, 72, 71, 73, 74, 85, 116, 125]
```

2026-11-25 6 → 2026-12-05 125（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4fcaf3dd11c2` · [字段定义](../../DATASET.md)*
