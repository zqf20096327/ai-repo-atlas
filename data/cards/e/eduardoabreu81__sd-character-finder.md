# eduardoabreu81/sd-character-finder

⭐ 19 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/eduardoabreu81/sd-character-finder) · 个人维护

**Stable Diffusion WebUI 离线角色/画风浏览扩展：标签一键进提示词**

面向 Stable Diffusion WebUI、Forge、Forge Neo 与 reForge 的扩展：在界面内离线浏览 39,006 个角色与 19,800+ 画师风格，数据来自 Danbooru、e621 与 AnimaDex。本地 SQLite 数据库支持按名称、标签、作品别名搜索，启动时以 SHA-256 与清单校验数据库完整性并提供修复重下载；可将角色标签与画师签名一键发送到 txt2img 提示词，支持收藏、历史记录与分页。占约 94 MB 额外磁盘空间，部分 Live Danbooru Tags 功能需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39,006 个角色与 19,800+ 画师风格的离线 SQLite 目录
- 同一角色可在 Danbooru/e621/AnimaDex 三源表示间切换
- 启动时 SHA-256 清单校验与验证重下载恢复机制
- 标签一键注入 txt2img，支持收藏与最近浏览

## 适用场景

- 忘记角色确切 tag 时在 WebUI 内搜索并插入提示词
- 浏览画师风格预览图，为生成挑选画风
- 离线环境下使用角色标签库

## 场景标签

`图像生成` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L10: > **Extension for Stable Diffusion WebUI, Forge and reForge**
> L14: Your ultimate **character encyclopedia** and **artist style discovery** tool directly inside your Stable Diffusion 

## 星数曲线

```mermaid
xychart-beta
    title "eduardoabreu81/sd-character-finder 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `db8510b678e2` · [字段定义](../../DATASET.md)*
