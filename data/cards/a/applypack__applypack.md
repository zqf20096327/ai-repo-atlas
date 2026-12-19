# applypack/applypack

⭐ 41 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/applypack/applypack) · [官网](https://applypack.dev) · 个人维护

**自托管的求职搜索 AI 控制台：找职位、验真、改简历到跟踪申请**

运行在自己电脑上的求职流程工具：监视 34 类职位源（12 家 ATS 服务商、聚合器、国家板、RSS），用确定性过滤加 AI 分类器按技术栈/资历/地点评分排序；提供真伪核查、基于事实门控的简历评分与 .docx 改写、求职信起草、面试问题生成、看板跟踪。支持 7 个可切换 AI 后端与自动故障转移，数据存于本地 Postgres。MIT 许可，无账号/遥测，Node 22 运行，也可 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 类职位源监视，12 家 ATS 服务商直连公司职位板
- 7 个 AI 后端可排序切换，错误/限流时自动故障转移
- 简历评分由单元测试代码计算，事实门控防止求职信编造数字
- 职位文本经不可信文本标记隔离，防止提示注入

## 适用场景

- 为软件工程师按技术栈定时筛选并验证真实职位
- 针对具体 JD 修改简历并生成求职信
- 用看板和统计页跟踪整个求职漏斗

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L56: - **🧠 A classifier with rules that burned me.** AI reads the full
> L198: Seven backends, and you can attach every subscription and key you own:

## 星数曲线

```mermaid
xychart-beta
    title "applypack/applypack 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 31 --> 42
    line [32, 33, 34, 35, 36, 39, 40, 41]
```

2026-11-20 32 → 2026-12-19 41（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `88e93e41b85d` · [字段定义](../../DATASET.md)*
