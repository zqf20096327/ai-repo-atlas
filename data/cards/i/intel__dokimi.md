# intel/dokimi

⭐ 53 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/intel/dokimi) · [官网](https://intel.github.io/dokimi/) · 组织维护

**评测 skill/文档/仓库指引是否真正帮助编码 agent 的工具**

Dokimi 通过开关式对照实验（on/off arms）检验 agent 上下文资源的效果：同一评测集在不同上下文条件下运行，由同一评分器打分并给出 p 值差异；支持 skill 新旧知识分析（四种声明结局）、仓库指引扫描、MCP 文档服务与 CLI 的对照评测、评分编码 agent 会话与离线回放、AI-Ready 徽章与报告生成。仓库扫描不做模型调用；agent 实验需所选 provider 或已登录 harness 及容器环境。Python 3.11+，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- on/off 配对实验：同一任务集、同一评分器、差异附 p 值
- skill 知识新颖性分析：四类声明结局（改进/已知/仍缺/变差）
- 仓库扫描可配置 --fail-on 使 CI 拦截失效指引
- scorecard 命令生成 AI-Ready 徽章与十二项行动报告

## 适用场景

- 发布前检查产品文档和 CLI 是否帮 agent 完成任务
- 压缩 skill 后对比 token 节省与知识保留
- 为编码 agent 准备度打分并在 CI 中回归检测指引失效

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7: Find out whether your agent's skills, documentation and repository instructions improve its work. Dokimi runs the sa
> L42: pip install dokimi

## 星数曲线

```mermaid
xychart-beta
    title "intel/dokimi 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 40 --> 54
    line [41, 42, 44, 45, 48, 51, 52, 53, 53]
```

2026-12-02 41 → 2027-01-01 53（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a8427c4abb9d` · [字段定义](../../DATASET.md)*
