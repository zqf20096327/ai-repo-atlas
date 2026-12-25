# sysnet4admin/_Book_k8sInfra

⭐ 535 · Shell · 推送 2026-12-23 · [GitHub](https://github.com/sysnet4admin/_Book_k8sInfra) · [官网](https://product.kyobobook.co.kr/detail/S000221973541) · 个人维护 · 中文 README

**韩文 Kubernetes/Docker 图书配套实验代码仓库**

韩国出版图书《最近开发者眼中的 Kubernetes/Docker》（Gilbut 出版，ISBN 979-11-407-2135-1）的配套代码库，提供按章节组织的实验文件：使用 Vagrant 与 VirtualBox 构建四节点 Kubernetes 集群，内容涵盖 Docker/Harbor 镜像构建、Jenkins CI/CD 与 GitOps、Prometheus/Grafana 监控体系，以及 Operator、OpenTelemetry、Argo CD/Rollouts、Cilium 与小型 LLM 实践。提供 OVA 镜像下载作为 Vagrant 之外的环境搭建途径，并在 Releases 中维护勘误表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按章节组织实验代码，覆盖从集群搭建到 GitOps 与可观测性
- 提供 OVA 镜像替代 Vagrant 搭建四节点集群，含 SHA256 校验
- 第 7 章含小型 LLM 与 Argo CD/Rollouts、Cilium 实验文件
- 提供附录 kubespray 多控制面集群构建方案与参考文档

## 适用场景

- 跟着图书章节搭建 Kubernetes 实验环境
- 练习 Docker 镜像构建、Harbor 仓库与 Jenkins CI/CD
- 练习 Argo CD/Rollouts 与监控组件部署

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L25: 이 저장소는 요즘 개발자를 위한 쿠버네티스/도커 책의 실습을 위한 코드를 제공합니다.
> L27: 베이그런트로 만든 가상 머신 위에 쿠버네티스 클러스터를 직접 구성하고, 도커와 하버, 젠킨스, 프로메테우스와 그라파나 제품군을 실습합니다. 7장에서는 오퍼레이터 패턴, 오픈텔레메트리, 아르고 CD와 아르고 
> L31: |경로|장|실습 내용|

## 星数曲线

```mermaid
xychart-beta
    title "sysnet4admin/_Book_k8sInfra 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 499 --> 538
    line [502, 504, 507, 512, 517, 518, 520, 521, 526, 527, 528, 529, 530, 531, 532, 534, 535, 535]
```

2026-11-26 502 → 2026-12-25 535（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eb731de85d2e` · [字段定义](../../DATASET.md)*
