# FindAny/ghfind

⭐ 310 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/FindAny/ghfind) · [官网](https://ghfind.com) · 组织维护 · 中文 README

**给 GitHub 开发者做 0–100 评分与风险信号分析的平台**

输入 GitHub 用户名即可得到六维度的确定性 0–100 评分、等级与风险信号（刷星、fork 农场、PR 刷量、机器人等），并可附带由报告模型撰写的文字报告；评分本身不含 LLM，公式与风险规则以公开 scoring/ 模块提供（TypeScript/Go/Python 三端口共享 fixtures），SDK 可本地复算已发布的扫描结果。同时提供开发者榜单、README 徽章、给 issue/PR 打标签的 GitHub App，以及 REST API、MCP 服务端、SDK 和 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性六维评分，公式与风险规则在公开 scoring/ 模块中可验证
- REST API、MCP 服务端、npm/PyPI SDK 与 CLI 多种接入方式
- GitHub App 自动为 issue/PR 打作者评分带标签，不阻塞不关闭
- 支持自选 OpenAI 兼容模型生成报告，key 仅存浏览器本地

## 适用场景

- 评估一个 GitHub 账号的作品质量与活跃真实性
- 按语言/组织/仓库浏览开发者榜单寻找人才
- 在仓库中用评分标签辅助 issue/PR 分流
- 用 SDK 本地复算并验证公开评分

## 场景标签

 · 领域:开发者工具/社区信任评分

## 证据(README 行号)

> L31: - **AI never changes the number.** The report model writes tags and prose from the fixed score.
> L60: - **REST** — `GET https://ghfind.com/api/score/{username}` returns a deterministic score with no auth and no LLM. O

## 星数曲线

```mermaid
xychart-beta
    title "FindAny/ghfind 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 284 --> 312
    line [286, 287, 288, 290, 292, 293, 294, 295, 296, 298, 302, 303, 305, 306, 307, 309, 308, 309, 310, 310]
```

2026-11-19 286 → 2026-12-18 310（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0c00dfb25ab6` · [字段定义](../../DATASET.md)*
