# XinaTian/MROffice

⭐ 4,884 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/XinaTian/MROffice) · [官网](https://mr-note.com) · 组织维护

**开源 Office 类编辑器套件：AI 直接编辑 Word/Excel/PPT 文件**

MR Office 是面向真实文件的 AI 办公套件，本仓库发布其五个编辑器（文档、表格、演示、PDF、代码）的源码，可自建、运行并嵌入自有应用。AI 以 Copilot 形式内嵌于各编辑器，对文件自身对象做修改并经用户确认后生效；还提供记忆图、引用来源的 AI 窗口。对外提供 MCP 服务器（创建/读取/编辑/导出 Office 文件）、npm React 组件包、托管 embed、OAuth 2.1 登录服务与 Electron 桌面壳。自托管编辑器遵循 AGPL-3.0，Office 格式支持与完整公式引擎等依赖托管 embed 或桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Copilot 直接编辑文件内对象，改动需用户确认且可撤销
- MCP 服务器让 Claude/ChatGPT/Cursor 等 MCP 客户端创建、编辑并导出 docx/xlsx/pptx/pdf
- 五个编辑器作为 React 组件发布于 npm，支持嵌入与自建（AGPL-3.0）
- 提供 Electron 桌面应用源码、托管 embed（Free 计划）与 OAuth 2.1 登录服务

## 适用场景

- 在浏览器或桌面端编辑真实 Word/Excel/PowerPoint/PDF 文件
- 把 Office 编辑器嵌入自己的 Web 应用并配合回调保存
- 让自己的 AI agent 通过 MCP 读写并导出 Office 文档
- 团队在线协作编辑并共享文档

## 场景标签

 · 领域:办公/文档工具

## 证据(README 行号)

> L25: MR Office is an AI office suite for real files: Word, Excel, PowerPoint and PDF, on the web and in a free desktop a
> L39: - **Copilot in every editor** — documents, spreadsheets, presentations, PDF and code. Select or circle what you mea
> L97: The five editors in this repository can be built into your own product under the AGPL-3.0: if people use a modified

## 星数曲线

```mermaid
xychart-beta
    title "XinaTian/MROffice 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1662 --> 6566
    line [2070, 2836, 4554, 4437, 5009, 5472, 5817, 6158, 4955, 5015, 5049, 5067, 5083, 5098, 5119, 5136, 5019, 5022, 5024, 4467, 4470, 4475, 4403, 4404, 4588, 4884]
```

2026-11-24 2,070 → 2026-12-23 4,884（+2,814）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a072dd32728e` · [字段定义](../../DATASET.md)*
