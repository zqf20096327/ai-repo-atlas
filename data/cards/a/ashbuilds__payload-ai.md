# ashbuilds/payload-ai

⭐ 572 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/ashbuilds/payload-ai) · 个人维护

**为 Payload CMS 提供 AI 文本/图像/语音生成工作流的插件**

以 Payload 插件形式为 CMS 加入 AI 内容生成能力：在文本与 RichText 字段上提供 Compose、Proofread、Translate、Rephrase 等操作，在上传字段提供语音与图像生成。通过插件配置接入 openai、anthropic、google、elevenLabs、minimax、imagineArt 六个 provider，支持按字段自定义提示词、访问控制与多租户凭证注入。基于 pnpm/npm 安装，参考图像编辑需自实现 resolveReferenceImage 回调，4.0.0 存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文本字段内置 Compose/Proofread/Translate/Rephrase 等生成操作
- 支持 six 个 provider 的凭证配置（环境变量或插件配置注入）
- 字段级提示词编辑器与访问控制（access.generate 等规则）
- RichText 编辑器通过 Lexical feature 集成

## 适用场景

- 在 Payload CMS 后台直接用 AI 生成和润色文章内容
- 多租户 CMS 中按实例注入不同 provider 凭证
- 按角色限制哪些用户可使用 AI 生成功能
- 在富文本编辑器内生成配图与语音

## 场景标签

`AI 写作` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: Payload AI adds AI-assisted content workflows to Payload CMS. Generate and edit text, create images and synthesize 
> L133: Supported provider keys: `openai`, `anthropic`, `google`, `elevenLabs`, `minimax`, and `imagineArt`. ImagineArt co

## 星数曲线

```mermaid
xychart-beta
    title "ashbuilds/payload-ai 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-23"]
    y-axis "stars" 563 --> 573
    line [564, 565, 566, 565, 566, 568, 569, 570, 571, 572, 572]
```

2026-11-24 564 → 2026-12-23 572（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b969a173c867` · [字段定义](../../DATASET.md)*
