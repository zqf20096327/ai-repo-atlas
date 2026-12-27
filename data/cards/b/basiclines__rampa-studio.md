# basiclines/rampa-studio

⭐ 17 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/basiclines/rampa-studio) · [官网](https://rampa.design) · 个人维护

**基于 OKLCH 的调色板生成工具，供 AI 编码助手与人类使用**

以 OKLCH 色彩空间为核心引擎的调色板生成器，提供三种形态：CLI（npx/brew/二进制分发）、JavaScript SDK（链式 API，与 CLI 标志一一对应）、Web 应用（rampa.studio）。通过配置明度/饱和度/色相的范围、11 种分布曲线、7 类色彩和谐与 16 种混合模式，在系统层面整组生成色阶；内置 APCA/WCAG 对比度 lint 工具。另附带 7 个面向 AI 编码助手的 Agent Skills，可用 npx skills 命令安装，使 agent 能调用该工具生成主题、状态色、数据可视化配色等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OKLCH 色彩空间的感知均匀色阶生成
- CLI / JavaScript SDK / Web 应用共享同一色彩引擎
- 11 种分布曲线与 7 类色彩和谐、16 种混合模式
- 7 个 Agent Skills 供 AI 编码助手安装使用

## 适用场景

- 为设计系统批量生成明度/饱和度可控的色阶
- 生成符合 WCAG 对比度的前景/背景色对
- 从品牌色扩展出完整多色相主题
- 让 AI 编码助手按技能规范生成图表或状态配色

## 场景标签

 · 领域:开发者工具/设计与前端

## 证据(README 行号)

> L5: Generate mathematically accurate, accessible color palettes from a base color using the OKLCH color space. Available
> L150: Rampa includes skills for AI coding assistants. Skills teach agents how to generate color palettes for common desi
> L269: **Free for individuals and developers.** Commercial integration requires a license.

## 星数曲线

```mermaid
xychart-beta
    title "basiclines/rampa-studio 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `db8459cfce6e` · [字段定义](../../DATASET.md)*
