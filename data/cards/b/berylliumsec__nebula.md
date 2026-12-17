# berylliumsec/nebula

⭐ 1,191 · Python · BSD-2-Clause · 推送 2026-12-17 · [GitHub](https://github.com/berylliumsec/nebula) · [官网](https://www.berylliumsec.com) · 个人维护

**让 AI agent 在授权范围内做安全研究与渗透测试的 harness**

Nebula 以 Project 为单位组织安全评估：用户定义范围、审批策略与预算，agent 使用 Kali 容器、浏览器、代理、SSH、notebook 等真实工具完成任务，所有命令产出带 SHA-256 凭据与不可变工件。Butler 组件监督各项目目标，处理卡滞恢复与升级请求；完成需引用证据且禁止自审批。范围判定为确定性策略而非模型决策；报告支持离线确定性 PDF 渲染与签名。安装方式在 README 可见范围之外，仅见源码安装标记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性范围策略：域名/CIDR/端口允许列表、时间窗口、禁止动作不由模型决定
- 每条命令记录 SHA-256 哈希、镜像摘要、策略版本与退出状态
- Butler 监督目标进度、自动恢复卡滞并在用量限额时在 Codex/Claude 间切换
- 证据链工件与带签发记录的确定性离线 PDF 报告

## 适用场景

- 对自有系统做 Web 应用与 API 授权评估
- 管理多个漏洞赏金项目的范围与证据
- 长期运行的漏洞研究并沉淀经验记忆

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  The security research harness that supervises its own agents, proves what they find, and learns from every engageme
> L26: Each engagement is a **Project**: its scope and rules of engagement, assets, browser sessions, terminals, code, not
> L71: - **Failover at usage limits.** When Codex or Claude stops at a usage, rate, or credit limit, the chat moves to the

## 星数曲线

```mermaid
xychart-beta
    title "berylliumsec/nebula 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1159 --> 1191
    line [1162, 1163, 1162, 1161, 1162, 1163, 1167, 1169, 1170, 1173, 1176, 1177, 1178, 1179, 1180, 1181, 1184, 1187, 1188, 1189, 1189]
```

2026-11-17 1,162 → 2026-12-17 1,189（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `38ddc90c3388` · [字段定义](../../DATASET.md)*
