# cisco-open/network-sketcher

⭐ 428 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/cisco-open/network-sketcher) · [官网](https://github.com/cisco-open/network-sketcher) · 组织维护

**给网络工程师的 AI 驱动网络设计工具，生成拓扑图与配置表**

Network Sketcher 提供三个版本：Local MCP 版将引擎封装为 MCP 服务器，供 Cursor、Claude Code 等 LLM 客户端通过工具调用直接设计网络；Online 版为浏览器 Web 服务（默认 localhost 运行）；Offline 版为桌面 GUI + CLI，不依赖 AI 即可运行。产品从结构化网络数据生成 L1/L2/L3 拓扑图（SVG/PPTX）、设备表与 AI Context 文件，并通过 Cisco Extension 转换器导入 ACI、Meraki、NetBox 等平台导出数据。限制包括：单用户、仅 stdio 传输、大网络出图耗时较长。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Local MCP 版以 stdio 运行，LLM 客户端通过工具调用直接执行 CLI 命令
- 生成 L1/L2/L3 拓扑图（SVG / PowerPoint）与 Excel 设备表，支持 draw.io / Visio 格式导出
- Cisco Extension 转换器支持从 ACI、Catalyst Center、Meraki、NetBox 等 10 类来源导入
- 生成 AI Context 文件供其他 LLM 审查或扩展设计

## 适用场景

- 通过对话让 AI agent 生成多站点 WAN/LAN 设计与拓扑图
- 把现有 Cisco/NetBox 库存导出转换为网络设计草稿
- 本地运行 Web 界面出图并导出 PowerPoint / Excel 交付物

## 场景标签

 · 领域:网络工程/网络自动化

## 证据(README 行号)

> L13: **Network Sketcher is an AI-native network design and diagramming tool. It generates L1/L2/L3 topology diagrams, de
> L85: - **Network Sketcher Offline** — Desktop GUI + CLI. Runs independently with the `network-sketcher_offline/` folder 
> L131: Network Sketcher Local MCP is the third edition of Network Sketcher. It wraps `network-sketcher_online/ns_engine/`

## 星数曲线

```mermaid
xychart-beta
    title "cisco-open/network-sketcher 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 412 --> 429
    line [416, 413, 417, 418, 419, 420, 421, 425, 427, 428, 428]
```

2026-11-02 416 → 2026-12-05 428（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `6f1c9c3c2eee` · [字段定义](../../DATASET.md)*
