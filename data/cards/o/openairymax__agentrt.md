# openairymax/agentrt

⭐ 1,192 · C · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/openairymax/agentrt) · [官网](https://atomgit.com/openairymax) · 组织维护 · 中文 README

**AgentRT 仓库的 CI/发布自动化工程文档**

该目录是 AgentRT 仓库的 .github/ 自动化工程说明：覆盖跨平台（Linux/macOS/Windows 及 RISC-V）构建与门禁测试、静态质量门禁、ASan/UBSan 检测、syscall 契约代码生成校验、签名发布流水线与镜像托管平台同步。面向想参与开发的贡献者，说明流水线触发条件、目录结构、四仓编译测试边界与版本发布流程；安装使用需参照仓库根 README。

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

- 9 个平台（Linux 5 / macOS 2 / Windows 2）的发布矩阵与干净环境安装核验
- Quality Gates 含 46 项伞仓门禁、ABI 冻结、安全扫描，fail-closed
- 发布采用 cosign 制品签名 + GPG，GitHub/Gitee/AtomGit 三端分发，AtomGit 为权威源
- 四仓（agentrt/sdk/ecosystem/products）按语言归属划分编译与测试边界

## 适用场景

- 为跨平台 C 项目搭建多平台构建与发布流水线
- 了解参与 AgentRT 开发时的门禁与贡献流程
- 参考多镜像托管平台（GitHub/Gitee/AtomGit）的发布同步机制

## 场景标签

 · 领域:开发工具/CI-CD 基础设施

## 证据(README 行号)

> L3: > 本目录承载 AgentRT 仓库的自动化工程：跨平台构建与测试、静态质量门禁、
> L17: - **每次 push / pull request**：在 Linux、macOS、Windows 上自动构建并运行

## 星数曲线

```mermaid
xychart-beta
    title "openairymax/agentrt 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-25", "2027-01-02"]
    y-axis "stars" 1187 --> 1249
    line [1243, 1244, 1242, 1241, 1194, 1193, 1192, 1192]
```

2026-12-04 1,243 → 2027-01-02 1,192（-51）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `f2f164c2fdad` · [字段定义](../../DATASET.md)*
