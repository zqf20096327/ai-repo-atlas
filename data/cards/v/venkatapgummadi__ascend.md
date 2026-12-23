# venkatapgummadi/ascend

⭐ 114 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/venkatapgummadi/ascend) · [官网](https://github.com/venkatapgummadi/ascend) · 个人维护

**给 CI/CD 团队提供四层安全扫描、构建门禁与 AI 同步的 DevSecOps 框架**

ASCEND 是一个四层 DevSecOps 框架：第 1 层在 CI/CD 流水线中集成 SAST/SCA/密钥扫描工具（CodeQL、Semgrep、SonarQube、Snyk 等）作为构建门禁；第 2 层覆盖容器与 IaC（Trivy、Checkov）；第 3 层为蓝绿/金丝雀/滚动部署提供质量门禁编排；第 4 层为可选的 AI 同步模块，用 AST 差异、ML 冲突分类与 LLM 解析处理代码冲突。提供 GitHub Actions、GitLab CI/CD、Jenkins、Azure DevOps 四个平台的参考配置，benchmark/ 下附可复现评估脚本，附 IEEE CARS 2026 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层架构：扫描门禁、容器/IaC 覆盖、多轨部署、AI 同步
- 提供 GitHub Actions/GitLab CI/Jenkins/Azure DevOps 四平台参考配置
- AI 同步层为可选模块，基于 AST 差异与 ML 冲突分类
- 评估基准使用公开输入（OWASP Benchmark），脚本随仓库发布

## 适用场景

- 在流水线中以构建门禁形式拦截 AI 编码助手引入的漏洞
- 为蓝绿/金丝雀等部署策略在晋升边界加质量门禁
- 按分阶段路线图在现有 CI 平台上增量引入安全扫描
- 多分支并行开发时同步 AI 提出的代码修改并处理冲突

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A four-layer DevSecOps framework that integrates automated security scanning directly into CI/CD pipelines with buil
> L62: ### 4. Enable the AI synchronization layer (optional)
> L33: 4. **AI-powered synchronization system** using AST differencing, ML conflict classification, and LLM-based resoluti

## 星数曲线

```mermaid
xychart-beta
    title "venkatapgummadi/ascend 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 113 --> 115
    line [114, 114]
```

2026-11-24 114 → 2026-12-23 114（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60e4ca7e89f1` · [字段定义](../../DATASET.md)*
