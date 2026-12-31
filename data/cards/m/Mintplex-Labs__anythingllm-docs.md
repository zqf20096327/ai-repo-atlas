# Mintplex-Labs/anythingllm-docs

⭐ 442 · MDX · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mintplex-Labs/anythingllm-docs) · [官网](https://docs.anythingllm.com) · 组织维护

**为 AnythingLLM 用户与贡献者提供的官方文档站**

Mintplex Labs 维护的 AnythingLLM 官方文档仓库，基于 Next.js/MDX 构建。README 描述文档的本地开发流程：git clone 后用 yarn 安装依赖并启动开发服务器；构建时通过脚本自动从 MDX 文件生成 llms.txt（结构化索引）与 llms-full.txt（完整 Markdown 文档），供 LLM 相关用途读取，也可用 yarn llms 单独重新生成。采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MDX 文档构建时自动生成 llms.txt 与 llms-full.txt
- 提供 yarn dev 本地开发与 yarn llms 单独再生成入口
- MIT 许可并接受社区贡献

## 适用场景

- 查阅 AnythingLLM 的安装与使用文档
- 以 llms.txt 形式让 LLM 读取全部文档内容
- 为 AnythingLLM 文档提交改进

## 场景标签

 · 领域:开发者文档

## 证据(README 行号)

> L3: ## Project Structure
> L34: `yarn build` runs `scripts/generate-llms.mjs` before `next build` to automatically generate `public/llms.txt` (stru

## 星数曲线

```mermaid
xychart-beta
    title "Mintplex-Labs/anythingllm-docs 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 437 --> 443
    line [438, 439, 438, 439, 438, 439, 440, 441, 440, 442, 442]
```

2026-12-02 438 → 2026-12-31 442（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4b4649d48920` · [字段定义](../../DATASET.md)*
