# bytedance/PatchEval

⭐ 242 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/bytedance/PatchEval) · [官网](https://patcheval.github.io/) · 组织维护 · 中文 README

**评估 LLM/Agent 修补真实漏洞能力的基准：230 个 CVE 案例与 Docker 评测环境**

PatchEval 是字节跳动发布的基准，用于评测大语言模型与编码 Agent 对真实世界漏洞的自动化修复能力。PatchEval-Verified 版本提供 230 个 CVE 案例，每个案例附带含漏洞仓库与验证入口的 Docker 镜像，覆盖 2015–2025 年 Go、JavaScript、Python 项目。工作流分两阶段：用 CLI 编码 Agent 生成补丁（内置 Codex/OpenCode/TraeCLI 适配器），再在 Docker 环境中运行加固后的 PoC 验证漏洞是否修复。限制：仅支持 Linux，本地拉取全部镜像需预留 500 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 230 个 CVE 案例，每个含漏洞仓库与验证入口的 Docker 评测镜像
- 两阶段工作流：CLI Agent 生成补丁 + Docker 动态验证
- 内置 Codex CLI、OpenCode、TraeCLI 三个 Agent 适配器
- 支持提交外部系统生成的补丁做独立评测

## 适用场景

- 评测不同 LLM 或编码 Agent 修复真实 CVE 的通过率
- 对比自研漏洞修复系统与已有 Agent 的补丁质量
- 复现论文中的漏洞修复基准实验

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L40: **PatchEval-Verified** evaluates LLMs and coding agents on automated repair of real-world vulnerabilities. This rep
> L21: * **[2026/07/24]** We release **PatchEval-Verified**, with updated Docker evaluation environments for 230 CVEs. In 

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/PatchEval 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-21", "2026-12-23"]
    y-axis "stars" 236 --> 243
    line [237, 238, 239, 240, 239, 240, 241, 242, 242]
```

2026-11-24 237 → 2026-12-23 242（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b0ad8e6521c8` · [字段定义](../../DATASET.md)*
