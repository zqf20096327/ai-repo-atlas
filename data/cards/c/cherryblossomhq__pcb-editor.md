# cherryblossomhq/pcb-editor

⭐ 21 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/cherryblossomhq/pcb-editor) · [官网](https://www.trycherryblossom.com) · 组织维护 · 中文 README

**浏览器内开源 PCB 编辑器，可让 AI 经 MCP 设计电路板**

开源的浏览器 PCB 编辑器，提供原理图绘制、布局布线、自动布线器、设计规则与电气检查，并支持 KiCad/Altium/EAGLE 导入与 Gerber/Kicad/Altium/STEP 导出。AI 通过两条路径接入：自有 MCP 服务器供 Claude、ChatGPT、Cursor 等 MCP 客户端调用设计工具，或使用托管应用内置的 Sakura copilot。每个 AI 操作都是受网表规则约束的普通编辑，可撤销回滚。整个编辑器可本地运行、无后端，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器让自有 AI 客户端在设计工具上操作项目
- 自动布线器基于 A*，支持网络类、逐网络线宽、BGA 扇出
- 导入 KiCad/Altium/EAGLE，导出 Gerber/BOM/贴片/STEP
- 工具调用按网表校验，拒绝短路网络或断开引脚的编辑

## 适用场景

- 用自然语言让 AI 选料、画原理图并布线成板
- 在浏览器中手工或 AI 混合编辑 PCB 并导出制板文件
- 按 JLCPCB/PCBWay/OSH Park 工艺参数做设计规则检查

## 场景标签

 · 领域:电子设计自动化/硬件工具

## 证据(README 行号)

> L9:  Build PCBs with AI, in an open-source editor that runs in your browser.
> L38: > data and KiCad's 3D models. Everything in this repository, the whole editor
> L63: Cherry Blossom is an editor made for AI to design in, not a chat box bolted onto

## 星数曲线

```mermaid
xychart-beta
    title "cherryblossomhq/pcb-editor 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11 --> 22
    line [12, 14, 16, 18, 19, 20, 21, 21]
```

2026-12-03 12 → 2026-12-17 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 low · 依据 README sha `5733eff1d034` · [字段定义](../../DATASET.md)*
