# datadrivenconstruction/OpenConstructionDesign

⭐ 322 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**开源 CAD-BIM 编辑器：人与 AI 用同一套工具共同建模**

免费的桌面/浏览器 CAD-BIM 编辑器，支持 IFC 导入导出与 ERP 连接，人与 AI 代理共用同一工具目录（2.1.1 版 221 个工具：89 读模型、132 改模型）。接入 AI 有三条路径：编辑器内置助手（Ctrl+J，产出可 Apply/Reject 的草稿，变更合并为一个撤销步骤）、任意支持 MCP over HTTP 的客户端连接编辑器或无窗口 CLI 服务，以及代理直接写 Lua 脚本经 ddc run/check 迭代构建。工具也可作单条命令或经 Python 包调用。许可证为 AGPL-3.0，提供 Windows/macOS(beta)/Linux 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑器、MCP 服务器、CLI 与 Lua 脚本四条途径操作同一模型
- MCP 工具目录：2.1.1 版 221 个工具（89 读、132 改）
- ddc check 对模型输出错误/警告，代理可据此修复脚本
- 支持 IFC 导入导出、xlsx 导出与 ERP 连接

## 适用场景

- 用自然语言让 AI 在建筑模型中布置家具、标记门窗、生成门表图纸
- 让命令行代理写 Lua 脚本生成钢构/木构节点模型并用 ddc check 验证
- 在 BIM 工作流中做 IFC 格式的导入导出与模型检查

## 场景标签

 · 领域:建筑工程/CAD-BIM

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that you and your AI use with the same tools.
> L53: Any client that speaks MCP over HTTP can connect. It gets the same catalog as the built-in
> L98: Nothing to connect. An agent that can write a file and run a command writes a Lua script, builds

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 50 --> 346
    line [74, 85, 116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294, 301, 305, 310, 311, 318, 322]
```

2026-12-02 74 → 2026-12-31 322（+248）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `78f657f43a18` · [字段定义](../../DATASET.md)*
