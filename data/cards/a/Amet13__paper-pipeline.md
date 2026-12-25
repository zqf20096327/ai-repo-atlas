# Amet13/paper-pipeline

⭐ 27 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Amet13/paper-pipeline) · 个人维护

**三个论文处理工具共享的 Rust 库与规范仓库**

paper-pipeline 是 paperlock、overfull、proofback 三个工具的共享库与标准仓库，本身不作为独立工具安装。内容包括 pipeline-core Rust crate（LaTeX 读取器，处理注释、花括号分组与命令调用，不做宏展开）、三工具共用的 finding-v1 JSON 输出 schema、共享设计系统 CSS 与主题脚本、自动化脚本及仓库标准。通过 git 依赖方式引入 crate，需固定 commit，未发布到 crates.io。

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

- pipeline-core：LaTeX 读取器（注释、分组、命令调用，无宏展开）
- 三工具统一输出 paper-pipeline/finding/v1 JSON schema
- 共享设计系统 CSS、字体与主题脚本由三个工具站点共用
- shared/MANIFEST 与 sync-shared.sh 脚本向各仓库同步共享文件

## 适用场景

- 为 paperlock/overfull/proofback 的开发引入共享 crate
- 保持三个论文流水线工具的输出格式一致
- 统一管理多个仓库的 CI 与发布流程

## 场景标签

 · 领域:科研工具/开发基础设施

## 证据(README 行号)

> L8: This repository is not a tool you install. It is what paperlock, overfull and proofback
> L13: |`pipeline-core`|`crates/pipeline-core`|Rust crate: a LaTeX reader (comments, `{...}` groups, `\cmd{arg}` calls, no
> L17: |Automation|`shared/*.yml`, `shared/*.sh`|Merge, release proposal and watchdog (paperlock, proofback); weekly cover

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paper-pipeline 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-25"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-17 27 → 2026-12-25 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8f3ac949d683` · [字段定义](../../DATASET.md)*
