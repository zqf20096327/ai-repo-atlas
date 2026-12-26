# PNGTRID/AnvilWiki

⭐ 246 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/PNGTRID/AnvilWiki) · [官网](http://anvil.wiki/zh/landing/) · 个人维护 · 中文 README

**给非程序员的游戏 wiki 模板：AI 对话产页、SEO 变现**

基于 Astro 7 与 Cloudflare Pages 的游戏内容站模板，纯静态输出、零适配器，面向想通过攻略站获取搜索流量并以广告变现但不会编程的用户。核心机制：agent 技能随仓库分发（`.agent/skills/`），在 ZCode / Claude Code 等工具中对话即可产出 MDX 页面，批量产页经八道质量门禁的 PR 管道审核合并；内置挖词选品、批量铺页、封面生成等 pnpm 脚本与双手册（学习 29 课+开发 9 课）。限制：必要开销为域名，AI 产页依赖外部对话式编码工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 agent 技能随仓库分发，对话即产页，AI 生成后自动跑构建质检
- 批量产页走 PR 门控管道：AI 写、8 道质量门禁验证、人工审核后合并
- SEO 工程化：sitemap/JSON-LD/hreflang/llms.txt 自动生成，Lighthouse 4×100
- 变现三件套（AdSense×3+联盟链接+建议位）默认关闭、config 驱动，收入不分成

## 适用场景

- 围绕 Roblox 或 Steam 新游零基础搭建攻略站并用广告变现
- 用 AI 助手从笔记或 YouTube 视频批量生成合规攻略页
- 一套工具运营多个游戏内容站并追踪 AI 引用来路

## 场景标签

 · 领域:游戏内容站/建站模板

## 证据(README 行号)

> L72: AnvilWiki 是一个**游戏 SEO 内容站模板**——用来快速搭建围绕某款游戏(Roblox、Steam 新游等)的攻略内容站,通过 SEO 获取流量,通过广告变现。**广告收入 100% 归你**:无平台抽成、无收入分成
> L81: - 🤖 **AI 对话即产页**:内容技能随仓库分发(`.agent/skills/`),对 ZCode / Claude Code / Codex 说「根据这些笔记写篇攻略」,产出自动通过构建质检;批量产页走 **PR 门控管道
> L93: fork 后用 ZCode / Claude Code / Codex / Cursor 打开仓库,直接对话即可产页。Agent 会自动加载仓库里的内容规范,生成后自动跑 `pnpm check-content && pnpm b

## 星数曲线

```mermaid
xychart-beta
    title "PNGTRID/AnvilWiki 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 237 --> 248
    line [238, 239, 240, 243, 242, 243, 246, 247, 246, 246]
```

2026-11-27 238 → 2026-12-26 246（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `581399b4b592` · [字段定义](../../DATASET.md)*
