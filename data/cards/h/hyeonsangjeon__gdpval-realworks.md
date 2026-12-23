# hyeonsangjeon/gdpval-realworks

⭐ 30 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hyeonsangjeon/gdpval-realworks) · [官网](https://hyeonsangjeon.github.io/gdpval-realworks/) · 个人维护

**在220个真实职业任务上评测LLM的可复现基准流水线**

围绕 GDPVal Gold Subset（220 个任务、9 个行业、44 个职业）构建的可复现评测项目：YAML 定义实验，GitHub Actions 执行批处理，产出文件型工件（表格、报告、演示文稿等），经确定性校验、Self-QA 与独立评分流水线打分，结果汇总到 React 静态仪表盘。执行模式含 code_interpreter、subprocess、Docker 沙箱与 json_renderer 四种。云端批处理需要 Azure OIDC、Hugging Face 写令牌与 API 预算；本地仪表盘仅需 Git 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 220 个真实职业任务、9 行业、44 职业的 Gold Subset 评测
- 执行完成、工件完整性、Self-QA、外部评分四类信号分离记录
- Docker 沙箱执行（断网与资源限制）及不可变镜像摘要解析
- 逐任务成本记录：推理成本与评分成本分开报告

## 适用场景

- 评测 LLM 在真实职业任务上产出文件的能力
- 搭建可复现的 LLM 评测流水线并留存运行证据
- 通过仪表盘对比各行业任务的完成率与外部评分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  A reproducible experiment pipeline and evidence dashboard for the GDPVal Gold Subset: 220 tasks across 9 sectors an
> L91: **configure -> execute -> preserve evidence -> grade -> compare**. A YAML file
> L92: defines the intervention; GitHub Actions records the run; the dashboard keeps

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/gdpval-realworks 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-24 29 → 2026-12-23 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `56f2c96428e9` · [字段定义](../../DATASET.md)*
