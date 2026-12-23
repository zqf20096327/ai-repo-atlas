# pizzafeastbuddies/tritobol-token_optimizer-

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/pizzafeastbuddies/tritobol-token_optimizer-) · [官网](https://github.com/pizzafeastbuddies/tritobol-token_optimizer-) · 个人维护

**本地 prompt 优化 CLI：去重复、计 token、保最新上下文**

Tritobol 是一个本地优先的 Python prompt 预处理工具，提供 CLI、库与 Web 界面三种形态。它不移除、不摘要改写内容，而是确定性地去重段落/行、清除空白噪音与装饰分隔线，仅在本地语法/解析校验通过时保守压缩 Python/JSON/YAML 代码块；当超过可选 token 预算时以滑动窗口保留最新文本并给出截断警告。token 计数使用捆绑的 DeepSeek V4.1 Flash tokenizer，也可加载其他模型的本地 tokenizer.json。附带本地敏感凭据与个人数据扫描替换功能，处理全程无网络请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性去重与噪音清理，代码块仅在本地校验通过后才压缩
- token 计数基于配置的 tokenizer，可加载任意本地 tokenizer.json
- 可选 token 预算下滑动窗口保留最新上下文，截断时输出 stderr 警告
- 本地扫描凭据形态值与个人数据，支持 skip/mask/off 三种模式

## 适用场景

- 在发送给 LLM 前压缩重复文本并控制 token 预算
- 批量预处理项目文档树并生成 JSON 节省报告
- 在 prompt 分享前本地遮蔽 API 密钥与个人信息

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: **trim + token + bolster** — a lightweight Python token preprocessor that removes
> L22: tokenizer locally; the optimizer, trimming pipeline, and token-budget logic are
> L63: The only runtime dependency is `tokenizers`.

## 星数曲线

```mermaid
xychart-beta
    title "pizzafeastbuddies/tritobol-token_optimizer- 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `8304ab00f134` · [字段定义](../../DATASET.md)*
