# alfredosdpiii/loki

⭐ 12 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/alfredosdpiii/loki) · 个人维护

**为 AI 编码代理做写入前确定性代码质量拦截的 Rust 工具**

Loki 以钩子形式嵌入编码代理与磁盘之间：在文件写入前并行运行 Ruff、Oxlint、mypy/tsc 等分析器、复杂度与克隆门控、内置 codehygiene 模型及 26 条免工具安全规则，拒绝携带精确诊断的坏写入，全程不调用 LLM。还封锁通过 shell 重定向写文件的绕行路径，仅针对本次编辑新增的问题报错，并阻止代理修改自身策略文件。提供 loki scan/slop 仓库级扫描与 CI 工作流，通过 cargo 安装单二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入前拦截：XSS、泄露密钥、注入、类型错误、复杂度热点与克隆
- 26 条免工具安全规则（SSRF、ReDoS、zip slip、原型污染等）
- 封锁 shell 重定向写文件的绕行路径，并保护自身策略文件不被代理篡改
- Rust 单二进制，钩子并行带时限，守护进程保持分析器缓存温热

## 适用场景

- 给 Claude Code/Codex 等 AI 编码代理加写入前质量门控
- 防止 AI 生成代码中的安全漏洞与复杂度堆积合入
- 在 CI 中对分支增量做扫描与严格检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Deterministic write-time code quality and anti-slop enforcement for AI coding agents.**
> L8: the exact diagnostic before the file changes, without calling an LLM.
> L154: Loki is a standalone Rust CLI binary with templates, shims, and vendored plugins

## 星数曲线

```mermaid
xychart-beta
    title "alfredosdpiii/loki 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-12-03", "2026-12-09", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6 --> 13
    line [7, 10, 11, 12, 12]
```

2026-10-31 7 → 2026-12-27 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `81779653be9b` · [字段定义](../../DATASET.md)*
