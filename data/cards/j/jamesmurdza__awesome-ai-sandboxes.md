# jamesmurdza/awesome-ai-sandboxes

⭐ 7 · CC0-1.0 · 推送 2026-12-29 · [GitHub](https://github.com/jamesmurdza/awesome-ai-sandboxes) · 个人维护

**面向开发者的 AI agent 沙箱运行环境清单**

按类别组织的沙箱服务目录：收录用于隔离运行 AI agent 与 AI 生成代码的托管平台、WASM/isolate 沙箱、持久 VM、桌面/computer-use 沙箱、移动 OS 沙箱、浏览器会话沙箱及各大云厂商方案。每条为一句产品事实描述，涉及隔离技术（Firecracker microVM、gVisor、Cloud Hypervisor）、SDK 形态、MCP 接入与计费/启动时间等可验证属性，仅做索引，不含安装与使用文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 8 个类别组织沙箱条目：托管平台、应用平台、WASM/isolate、持久 VM、桌面、移动 OS、浏览器、超大规模云
- 每条注明隔离技术与接口形态（SDK/CLI/MCP/SSH/API）
- 覆盖 computer-use 与 browser-use 等专门沙箱类型

## 适用场景

- 为 agent 项目挑选代码执行或 computer-use 沙箱服务
- 对比各家沙箱的隔离技术与接入方式
- 查找可自托管或开源的沙箱方案

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A curated list of sandboxes for running AI agents and AI-generated code in isolated environments.
> L11: Hosted, pay-as-you-go sandbox services built specifically for AI agents:

## 星数曲线

```mermaid
xychart-beta
    title "jamesmurdza/awesome-ai-sandboxes 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 8
    line [3, 5, 7, 7]
```

2026-12-19 3 → 2026-12-31 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6f5584d694c8` · [字段定义](../../DATASET.md)*
