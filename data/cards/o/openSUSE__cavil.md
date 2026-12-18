# openSUSE/cavil

⭐ 67 · Perl · GPL-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/openSUSE/cavil) · 组织维护

**给发行版包做法律审查与 SBOM 生成的系统**

面向 RPM/DEB/tarball 等包格式的法律审查与 SBOM 系统，被 openSUSE Tumbleweed、Leap 及 SUSE Linux Enterprise 的开发流程使用。核心机制：约 28,000 条人工策展的许可模式匹配 2,000 种许可组合（500 个 SPDX 表达式），配套律师维护的风险评级与人工审批工作流；机器学习文本分类器用于过滤约 80% 误报的扫描噪声，输出的 SPDX 3.0.1 SBOM 面向欧盟 CRA 与 BSI TR-03183-2 要求。README 明确声明报告不构成法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28,000 条策展模式匹配 500 个 SPDX 表达式的许可检测
- 生成符合 CRA/BSI TR-03183-2 与 CISA 最低要素的 SPDX 3.0.1 SBOM
- ML 文本分类器自动消解约 80% 误报的扫描噪声
- MCP 接入、REST API 及 OBS/Gitea bot 集成

## 适用场景

- 为软件包发布前生成符合 CRA 要求的 SBOM
- 对包内 vendored 子组件做许可与供应链排查
- 建立律师参与的法律风险审批工作流

## 场景标签

 · 领域:软件合规/供应链安全

## 证据(README 行号)

> L5: Cavil is a legal review and Software Bill of Materials (SBOM) system. It is used in the development of
> L50: Cavil relies on a machine learning model for text classification. The pattern matching that identifies clusters of
> L64: the rest of the guide covers installing directly on a host. Either way, Cavil needs the AI classifier described the

## 星数曲线

```mermaid
xychart-beta
    title "openSUSE/cavil 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-03", "2026-12-18"]
    y-axis "stars" 65 --> 68
    line [67, 66, 67, 67]
```

2026-11-19 67 → 2026-12-18 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `919514ba8ba8` · [字段定义](../../DATASET.md)*
