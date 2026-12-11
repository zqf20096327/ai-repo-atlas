# fedbiomed/fedbiomed

⭐ 92 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/fedbiomed/fedbiomed) · [官网](https://fedbiomed.org) · 组织维护

**面向生物医学研究的联邦学习协作框架**

Fed-BioMed 是一个开源项目，基于 Python、PyTorch 与 Scikit-learn，支持在非中心化方式下开展统计分析与机器学习，涵盖联邦学习与联邦分析。架构包含 node、researcher 等组件：节点通过 CLI 启动并管理本地数据集，researcher 端以 Jupyter Notebook 或脚本方式发起训练；另提供基于 Flask 与 ReactJS 的 Node GUI 用于数据集管理与部署，支持多节点同机部署、HTTPS 证书配置与调试模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Python/PyTorch/Scikit-learn 的联邦学习与联邦分析框架
- pip 一条命令安装 node、node-api、gui、researcher 多组件
- Node GUI（Flask + ReactJS）管理与部署数据集，支持 HTTPS 与多 GUI 实例
- 提供 researcher notebook（MNIST 联邦平均示例）与脚本两种运行方式

## 适用场景

- 跨机构医疗数据在不集中存储的前提下开展联合模型训练
- 在多台机器上部署测试节点并统一由 researcher 端发起联邦实验
- 通过 GUI 向联邦节点上传和部署本地数据集

## 场景标签

 · 领域:生物医学/联邦学习

## 证据(README 行号)

> L15: Fed-BioMed is an open source project focused on empowering healthcare using non-centralized approaches for statisti
> L17: The project is currently based on Python, PyTorch and Scikit-learn, and enables developing and deploying collaborat

## 星数曲线

```mermaid
xychart-beta
    title "fedbiomed/fedbiomed 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-11"]
    y-axis "stars" 90 --> 94
    line [93, 92, 91, 92, 92]
```

2026-11-12 93 → 2026-12-11 92（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `fab19fa2dd1d` · [字段定义](../../DATASET.md)*
