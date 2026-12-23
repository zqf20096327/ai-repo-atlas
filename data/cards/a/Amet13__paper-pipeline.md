# Amet13/paper-pipeline

⭐ 27 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Amet13/paper-pipeline) · 个人维护

**论文处理流水线的共享库与三工具一致性标准仓**

paper-pipeline 是 paperlock、overfull、proofback 三个论文处理工具共享的资源库：核心是 pipeline-core Rust crate，提供不展开宏的 LaTeX 读取器（解析注释、花括号分组、\cmd{arg} 调用）与共享 Severity；另有 finding-v1 JSON 格式、三工具站点共用的设计系统 CSS、仓库标准与 CI 脚本。仓库本身不安装，通过 git 依赖以固定 commit 引入 pipeline-core，用 sync-shared.sh 脚本向各仓库分发共享文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pipeline-core：无宏展开的 LaTeX 读取器 Rust crate
- 统一 finding/v1 JSON 输出格式（JSON Schema）
- MANIFEST+sync-shared.sh 跨仓库同步共享文件机制
- 共享设计系统 CSS 与仓库标准

## 适用场景

- 为三个流水线工具的开发提供共享 LaTeX 解析能力
- 跨多个仓库保持文件、样式与仓库配置一致

## 场景标签

 · 领域:科研工具/开发基础设施

## 证据(README 行号)

> L8: This repository is not a tool you install. It is what paperlock, overfull and proofback
> L13: |`pipeline-core`|`crates/pipeline-core`|Rust crate: a LaTeX reader (comments, `{...}` groups, `\cmd{arg}` calls, no
> L30: pipeline-core = { version = "0.3.0", git = "https://github.com/Amet13/paper-pipeline", rev = "<commit>" }

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paper-pipeline 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-17 27 → 2026-12-23 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d446fdb1e265` · [字段定义](../../DATASET.md)*
