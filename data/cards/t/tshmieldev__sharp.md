# tshmieldev/sharp

⭐ 36 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tshmieldev/sharp) · 个人维护

**浏览器扩展：按你的一句话标准用 LLM 过滤 X 时间线**

Chrome/Firefox 扩展，用自然语言描述想看或不想看的内容，由分类模型对每条帖子打分并按滑块阈值折叠进 Hidden 行。支持按作者豁免/隐藏规则、模型前拦截的屏蔽词、用错误标注示例纠正模型、未判定帖子先占位防跳动；分类模型经 OpenRouter/Vercel AI Gateway/TypeSafe AI 访问，也可换任意聊天模型。无自有服务器与账号，API key 存本地、直接向提供商付费。安装走应用商店或 Bun 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言定义过滤规则，分类模型逐帖打分并给出置信度
- 近阈值帖子置于着色横幅后，阈值可调
- 标注纠正作为示例回传模型；可同步告知 X 不感兴趣
- 图片仅在文字存疑时先转为文字描述再判定

## 适用场景

- 隐藏 X 时间线上的加密币推销和钓鱼贴
- 只保留软件工程相关内容
- 给 YouTube 做 Shorts/缩略图/灰度等降噪（不依赖模型）

## 场景标签

 · 领域:效率/内容过滤工具

## 证据(README 行号)

> L5: Filter your X timeline with an AI model you choose and pay for directly.
> L39: - **A classifier by default.** A decision model scores every post: fast, nearly
> L41:  you set where the lines fall. Reach it through OpenRouter, Vercel AI Gateway or

## 星数曲线

```mermaid
xychart-beta
    title "tshmieldev/sharp 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-03", "2026-12-04", "2026-12-17", "2026-12-18"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 35, 36, 36]
```

2026-11-19 32 → 2026-12-18 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `28feb8273f01` · [字段定义](../../DATASET.md)*
