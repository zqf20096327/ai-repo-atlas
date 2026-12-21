# derailed-dash/gemini-review-action

⭐ 21 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/derailed-dash/gemini-review-action) · [官网](https://github.com/derailed-dash/gemini-review-action) · 个人维护

**给 GitHub 仓库提供 Gemini 驱动的 PR 审查与 Issue 自动分类**

以 GitHub Action 形式安装的自动化工具：扫描 PR diff，结合代码库上下文（小仓库全量载入，大仓库按文件树稀疏加载）调用 Google Gemini 生成逐行代码审查意见，输出结构化 JSON 并以 GitHub suggestion 块形式发布；同时按文本描述与截图对 Issue 打标签分类。支持 Gemini API Key 或 Google Cloud WIF 认证、TOML 自定义提示词、上下文缓存计费优化，并声明可作为已弃用的 run-gemini-cli 的直接替代。MIT 许可，以 composite action 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PR 逐行 AI 审查与 Issue 自动打标分类
- 混合代码库上下文：按仓库大小切换全量/稀疏模式
- 结构化输出（Pydantic 校验）与原生 ```suggestion 交互建议
- 支持 Vertex AI 上下文缓存与费用遥测报告

## 适用场景

- 在 CI/CD 流水线中对每个 PR 自动执行代码审查
- 用 /gemini-review 评论按需触发审查
- 自动为新进 Issue 打标签并排序优先级

## 场景标签

`代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Automated, Google Gemini-based Pull Request reviews and Issue Triaging for all your GitHub repositories and CI/CD 
> L21: - **AI-Powered Code Reviews**: Automated, constructive line-specific feedback on Pull Requests using Google Gemini 
> L32: - **Fast-Execution Composite Action**: Avoids containerisation build/pull latency (no slow `docker build` on every 

## 星数曲线

```mermaid
xychart-beta
    title "derailed-dash/gemini-review-action 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-22 20 → 2026-12-21 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7fb25713bbc7` · [字段定义](../../DATASET.md)*
