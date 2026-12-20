# guanmo-ai/awesome-agent-mcp

⭐ 4 · JavaScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/guanmo-ai/awesome-agent-mcp) · [官网](https://guanmo-ai.github.io/awesome-agent-mcp/) · 个人维护 · 中文 README

**国内厂商官方 MCP/Skill/CLI 索引，供 Agent 检索接入**

由观默维护的社区信息索引，收录 105 个国内厂商官方出品的 MCP Server、Agent Skill 与 CLI，按出行生活、办公协作、支付金融、云和开发等 7 个分类组织，标注权限级别（只读/可执行/涉及资金）、使用门槛与核验状态。通过 llms.txt、llms-full.txt、services.json 三种格式供 Agent 或程序读取，并附一段可直接发给 Agent 的提示词；可选安装 agent-mcp-finder Skill 辅助检索。只收厂商官方出品，社区封装不收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 105 个服务、7 个分类，全部限定厂商官方出品
- 提供 llms.txt 与 services.json，原生支持 Agent 读取
- 按权限与资金风险分级（只读/可执行/涉及资金）
- 附 agent-mcp-finder 可选 Skill

## 适用场景

- 让 Agent 查找某国内服务的官方 MCP 接入方式
- 为接入地图、网盘、支付等服务挑选官方工具
- 了解国内厂商 MCP/Skill 生态覆盖范围

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3:  Awesome Agent MCP
> L33: > 只收**厂商官方**出品的 MCP Server、Agent Skill 与命令行工具（CLI），社区封装不收。
> L212: - **类型**：`MCP` 是 Agent 调用外部服务的标准接口；`Skill` 是教 Agent 使用某个服务的说明文档；`CLI` 是 Agent 可以直接调用的命令行工具。

## 星数曲线

```mermaid
xychart-beta
    title "guanmo-ai/awesome-agent-mcp 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2b7456efdb28` · [字段定义](../../DATASET.md)*
