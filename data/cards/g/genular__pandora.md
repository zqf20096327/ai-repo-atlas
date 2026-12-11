# genular/pandora

⭐ 141 · Vue · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/genular/pandora) · [官网](https://atomic-lab.org) · 组织维护

**面向生物医学研究者的预测建模与组学数据分析平台**

PANDORA 是由 aTomic Lab 开发维护的研究平台，针对生物医学高维数据设计统计方法，支持预测建模、生物标志物发现与 OMICS 数据综合分析，用于系统生物学研究。部署方式为 Docker 容器，从 DockerHub 拉取预构建镜像，通过浏览器访问 Web 界面；README 给出最低硬件建议（64GB 内存、8 核 CPU），并提供完整的重装清理步骤。引用两篇关联论文（SIMON 自动化机器学习系统）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持预测建模、生物标志物发现与 OMICS 数据分析
- Docker 一键部署，浏览器访问 Web 界面
- 统计方法面向生物医学高维数据设计
- 关联发表两篇免疫/机器学习论文（SIMON）

## 适用场景

- 对高维生物医学组学数据做预测建模
- 开展疫苗免疫反应等生物标志物发现研究
- 在实验室环境部署统一的组学数据分析平台

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L10: `PANDORA` is a research platform developed and maintained by aTomic Lab. It leverages advanced statistical methodol
> L33: docker run --rm --detach --name genular --tty --interactive --env IS_DOCKER='true' --env TZ=Europe/London --oom-kil

## 星数曲线

```mermaid
xychart-beta
    title "genular/pandora 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 140 --> 142
    line [141, 141]
```

2026-12-10 141 → 2026-12-11 141（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d54c66680284` · [字段定义](../../DATASET.md)*
