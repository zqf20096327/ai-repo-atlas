# datadrivenconstruction/OpenConstructionDesign

⭐ 138 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**开源 CAD-BIM 编辑器：人与 AI 用同一套 144 工具建模**

用 Rust 编写的 CAD-BIM 编辑器，自带几何内核与文件读取器，项目为含完整变更历史的单个 SQLite 文件。支持桌面、浏览器（WebAssembly）与命令行三种形态，IFC 2X3/4/4.3 读写，与同团队的开源施工 ERP 通过文件包衔接。AI 部分：编辑器内置助手、经 MCP 接入的外部 agent 与 CLI 调用同一份 144 工具目录（65 读、79 写），所有写入先以草稿预览、按 Apply 才生效。AI provider 由用户自配（本地模型服务器或 chat completions 兼容服务），未配置则不发出请求。桌面版可离线使用，无需账号。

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

- 人、AI 助手与 MCP agent 共用同一 144 工具目录（65 读 79 写）
- 写入先以草稿预览，Apply 才生成一步可撤销的变更
- IFC 2X3/4/4.3 读写，支持 DWG/DXF、STEP、BCF 等多种格式
- 内置 MCP 服务器（127.0.0.1:47621，token 鉴权）供外部 agent 接入

## 适用场景

- 用 AI 起草建筑模型后人工检查并应用变更
- 无网络离线环境下的 CAD-BIM 建模与出图
- 通过 MCP 让外部 agent 操作 BIM 模型
- 将模型修订包交给施工 ERP 生成估价与采购

## 场景标签

 · 领域:建筑/工程/CAD-BIM

## 证据(README 行号)

> L27: OpenConstructionDesign is a CAD-BIM editor written in Rust, with its own geometry kernel and file
> L136: - **Your provider or none.** The editor runs no AI service of its own. Use a local model server

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 151
    line [6, 62, 70, 72, 71, 73, 74, 85, 116, 125, 130, 138, 138]
```

2026-11-25 6 → 2026-12-08 138（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `897f00952e4c` · [字段定义](../../DATASET.md)*
