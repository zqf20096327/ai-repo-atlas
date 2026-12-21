# openairymax/agentrt

⭐ 1,193 · C · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/openairymax/agentrt) · [官网](https://atomgit.com/openairymax) · 组织维护 · 中文 README

**AgentRT 仓库的 CI/CD 与多平台发布工程文档**

该 README 描述 AgentRT 仓库 `.github/` 目录承载的自动化工程：覆盖 Linux/macOS/Windows 三平台构建与门禁测试、ASan/UBSan 检测、ABI 冻结等质量门禁，以及九平台（Linux 5/macOS 2/Windows 2）的发布流水线。发布采用自包含安装包、干净环境离线安装核验、cosign+GPG 签名，并三段式分发到 GitHub/Gitee/AtomGit，以 AtomGit 为权威源。四个协作仓（agentrt/sdk/ecosystem/products）按语言归属划分编译与测试边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九平台发布矩阵：Linux x86-64/32、arm、riscv-64，macOS、Windows
- fail-closed 发布：任一平台失败或干净环境核验不通过即阻断
- cosign 制品签名 + GPG，三段式幂等发布流程
- GitHub/Gitee/AtomGit 三端镜像同步，AtomGit 为权威源

## 适用场景

- 了解 AgentRT 的构建、测试与发布流程如何运作
- 为多平台 C 项目设计 CI/CD 与跨仓流水线时参考
- 参与 AgentRT 开发前了解门禁与贡献要求

## 场景标签

 · 领域:AI 基础设施/Agent 运行时工程

## 证据(README 行号)

> L1: # AgentRT `.github/` — 自动化与发布工程
> L67: - **机制核与产品件的真实编译、跨平台测试与发行**只在 `agentrt`：C 构建系统
> L103: 发布面以 AtomGit 为权威源

## 星数曲线

```mermaid
xychart-beta
    title "openairymax/agentrt 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1188 --> 1249
    line [1242, 1243, 1242, 1243, 1244, 1242, 1241, 1194, 1193, 1193]
```

2026-11-22 1,242 → 2026-12-21 1,193（-49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `2014df285e2a` · [字段定义](../../DATASET.md)*
