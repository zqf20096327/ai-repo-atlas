# 0xwi11iam/Suijin

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/0xwi11iam/Suijin) · 个人维护 · 中文 README

**面向漏洞赏金猎人与 CTF 选手的自主 Web 渗透测试 AI Agent 框架**

Suijin 是一个开源的全自主红队/Web 应用渗透测试框架，基于 LangGraph 构建。用户指定目标后，系统进行侦察、拆分任务车道并并行生成多个专家 agent（含 IDOR、注入、SSRF 等 9 类漏洞专家），发现须经实际运行 POC 并获得目标返回的标记才被确认为 finding。提供浏览器操作台（chats、swarm、mesh、findings 等页面）、终端 TUI、哈希链审计日志，以及通过 `suijin box` 管理的容器化运行环境（OrbStack/Docker）。开发者标注项目仍在积极开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 并行 agent swarm：任务车道队列、空闲 agent 自动认领、跨 agent 消息 mesh
- finding 需 POC 实际运行且目标返回验证标记，证据内容寻址且防篡改
- 观测引擎从累积 HTTP 证据中确定性检测 IDOR 与访问控制缺口
- 内置练习靶场（15 个服务、约 100+ 漏洞实例、22 个 flag）供安全演练

## 适用场景

- 对漏洞赏金项目范围内的目标运行自主侦察与验证，产出带证据的 finding
- 渗透测试团队多 agent 分工测试同一目标并共享已排除路径
- CTF 练习中切换 profile 以夺旗为目标运行 agent
- 安全研究者通过链式验证测试为 agent 平台评分

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Your team of fully autonomous web app pentesters and red teamers for any situation.
> L45: You point it at a target. It maps the landscape, splits the work into
> L209: Suijin is two programs and a contract between them: a Python backend

## 星数曲线

```mermaid
xychart-beta
    title "0xwi11iam/Suijin 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 97
    line [25, 33, 43, 44, 49, 51, 53, 54, 55, 78, 85, 86, 87, 89, 91, 91]
```

2026-11-26 25 → 2026-12-25 91（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `61e7bb623677` · [字段定义](../../DATASET.md)*
