# king-no-crown/hunt

⭐ 7 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/king-no-crown/hunt) · 个人维护

**在 Claude Code 中复现并定位防火墙/网关设备功能缺陷的技能**

以 Claude Code skill 形式分发，面向防火墙/网关设备的 Web 配置面→Agent 控制面→VPP 数据面三层做缺陷复现与层级定位。Learning Mode 把真实用户操作流程固化为可复用的功能档案，Positioning Mode 复现报告的缺陷并定位到具体层级；核心是硬门禁状态机（1 个档案门 + 4 个状态机门，仅 pass/blocked 两种状态），禁止在没有时间戳文件级证据时得出结论，带缺口放行需用户原话确认并绑定缺口哈希。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Learning / Positioning 双模式，功能档案以「一功能一文档」形式积累
- 1 档案门 + 4 状态机硬门禁，仅 pass/blocked，无部分通过
- 通过 chrome-devtools MCP 做浏览器复现并自动采集 Network/Console
- 钩子接入 PreToolUse 与 Stop，缺口放行需用户原话并绑定哈希

## 适用场景

- 复现并定位安全策略保存后未生效的设备缺陷
- 把测试工程师的操作流程沉淀为可复用功能档案
- 跨 Web/Agent/VPP 三层日志对齐时间线做根因归层

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L6: **hunt-skill is a Claude Code skill for reproducing and localizing device-feature bugs on firewall / gateway applian
> L35: ## 3. Gates: 1 archive frontier + 4 state-machine gates (hard gates)

## 星数曲线

```mermaid
xychart-beta
    title "king-no-crown/hunt 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-28 7 → 2026-12-31 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0059a3e02b19` · [字段定义](../../DATASET.md)*
