# FastBuilderAI/safesemantics

⭐ 26 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/FastBuilderAI/safesemantics) · [官网](https://fastbuilder.ai/safesemantics/) · 组织维护

**为 AI 应用与 agent 提供 139 条安全防御规则的规则集**

开源的 AI 安全规则集，覆盖 14 个攻击域共 139 条攻防规则，包括提示注入、越狱、数据外泄、工具滥用、RAG 安全、MITRE ATLAS、隐私合规等。规则以文件或 MCP 服务器形式供 agent 读取查询，在执行动作前据此决定继续、拒绝或请求人工批准。项目本身不扫描或拦截流量，决策仍由模型做出；作者明示未在独立数据上测试，并建议配合权限限制、输入校验等非模型依赖的控制使用。支持在 frameworks/ 目录放入自定义攻击 JSON 并重跑 generate.py 重新聚类。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个攻击域、139 条攻击-防御规则，映射为拓扑记忆图
- 以文件（safesemantics.md）或 MCP 服务器两种方式供 agent 查询规则
- 内置 AgentsID 移植的 MCP 服务器安全姿态扫描工具（纯 Python 零依赖）
- frameworks/ 目录支持添加自定义攻击框架并重新生成

## 适用场景

- 给自动编码 bot 或 RAG agent 在调用工具前查安全规则
- 按 MITRE ATLAS 14 阶段梳理 AI 攻击生命周期防护项
- 按 GDPR/EU AI Act/HIPAA 检查 AI 应用的合规条目
- 扫描外部 MCP 服务器的可注入性与权限边界

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: **SafeSemantics** is an open-source set of 139 security rules for AI apps and agents. Each rule names an attack or 
> L21: SafeSemantics maps **14 AI security domains** and **139 attack-defense rules** into a topological memory graph usin

## 星数曲线

```mermaid
xychart-beta
    title "FastBuilderAI/safesemantics 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-25 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `72e5088123b0` · [字段定义](../../DATASET.md)*
