# Mexes-GM/booru-prompt-gallery

⭐ 34 · TypeScript · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/Mexes-GM/booru-prompt-gallery) · [官网](https://booru-prompt-gallery.vercel.app/) · 个人维护

**为图像生成者从 booru 站点提取并清洗可用提示词**

一个 Next.js Web 应用：从 Danbooru、Gelbooru、e621 等五个 booru 站读取帖子标签，生成可直接粘贴到图像生成器的提示词。核心机制包括标签清洗（移除艺术家名、元数据等）、智能标签合并与冲突排除（300+ 规则）、按 33 个子类别的分类分组，以及 Merge/Pack/AI Convert 等模式。面向制作 LoRA 与 checkpoint 的图像生成用户。需 Node.js 24.12+ 与配套 Cloudflare Worker 运行；数据库为可选组件。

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

- 五个 booru 站点聚合浏览与一键复制提示词
- 标签清洗、智能合并与 300+ 冲突排除规则
- 7 大类/33 子类的标签分类体系支撑分组与打包
- AI Convert 将标签提示词转为自然语言（自带配额或用户 API key）

## 适用场景

- 为测试 LoRA 或 checkpoint 快速构造真实图像对应的提示词
- 从 Danbooru 帖子复制按角色/服装/姿势分类的提示词
- 围绕一张基础提示词批量生成变体

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: I make LoRAs and checkpoints, and I was spending way too much time writing prompts to test them. Booru sites like D
> L17: You search for a character, an outfit, a pose or anything else, scroll through real posts, and copy a prompt with o
> L72: - **AI Convert**: turn tag prompts into natural language. 10 free requests a day, or unlimited with your own API ke

## 星数曲线

```mermaid
xychart-beta
    title "Mexes-GM/booru-prompt-gallery 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-26", "2026-12-08"]
    y-axis "stars" 28 --> 35
    line [29, 31, 32, 33, 34, 34]
```

2026-11-08 29 → 2026-12-08 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `580bef5f4757` · [字段定义](../../DATASET.md)*
