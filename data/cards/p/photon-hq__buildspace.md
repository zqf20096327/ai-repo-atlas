# photon-hq/buildspace

⭐ 15 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/photon-hq/buildspace) · [官网](https://photon.codes) · 组织维护

**为快速交付团队提供可复用 GitHub Actions 发布流水线**

以三层结构组织的 CI/CD 自动化仓库：Workflows 提供即插即用的发布流水线（容器镜像、npm 包、Swift/macOS pkg 等），Blocks 是组合 setup/构建/打包/发布的兼容配方，Primitives 是无发布策略的单一操作 action。核心机制是 stage-then-promote：合并到 main 暂存构建，经审批后提升已存储的候选，不在提升时重建。通过引用 photon-hq/buildspace 下的 workflow 文件并固定 commit SHA 使用；仓库自身无 release/tag，旧 v1.x tag 已删除。部分 AI 检查与旧版发布路径需 OPENAI_API_KEY 或 ANTHROPIC_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层复用结构：Workflows / Blocks / Primitives
- stage-then-promote 流程：staging 时生成候选，审批后提升，无需重建
- 容器镜像按 digest 推送并附带 OCI 1.1 attestation，可由 admission controller 验证来源
- 通过固定 commit SHA 引用，仓库自身无 release/tag

## 适用场景

- 为容器镜像建立合并后暂存、审批后提升的发布流程
- 内部 npm 包发布到 GitHub Packages 并附带 Rust crate 构建
- Swift macOS 安装包发布并推送到 Jamf
- 在 PR 中自动检查 README 是否过期

## 场景标签

 · 领域:开发工具/CI-CD

## 证据(README 行号)

> L9: **Reusable GitHub Actions blocks and workflows for fast shipping teams**
> L11: BuildSpace gives you three layers of CI/CD automation:
> L104: Package and Swift stage/promote workflows do not use AI API keys. AI checks and

## 星数曲线

```mermaid
xychart-beta
    title "photon-hq/buildspace 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8dcce792054d` · [字段定义](../../DATASET.md)*
