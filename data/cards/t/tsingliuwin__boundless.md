# tsingliuwin/boundless

⭐ 15 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/tsingliuwin/boundless) · [官网](https://github.com/tsingliuwin/boundless/releases) · 个人维护 · 中文 README

**GPUI 无限手绘白板，AI 智能体直接在画布上作画**

用 Rust + GPUI 编写的 Excalidraw 风格无限白板：画笔带压感、rough 风格手绘抖动线条、五种填充、多页面与 PowerPoint 式放映。内置 rig 驱动的多轮工具调用 AI 智能体，流式输出并直接操作画布元素；内置 slides/comic/mindmap 等六个 SKILL.md 技能，自定义技能放入用户目录即生效。提供 Windows 安装包/绿色版与 macOS Apple Silicon 安装包，源码构建需 Rust nightly 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rig 驱动的多轮工具调用智能体，直接把元素画到画布
- 任意 OpenAI 兼容端点可用（OpenAI/DeepSeek/本地 Ollama）
- 内置六大创作技能，技能为 SKILL.md 文件、不改代码即可扩展
- 压感笔迹、手绘渲染、多页面全屏放映

## 适用场景

- 手绘风格画演示幻灯片与思维导图
- 把文章内容画成插画解释图
- 白板手绘草图与课堂黑板报式海报

## 场景标签

 · 领域:创意绘图/桌面工具

## 证据(README 行号)

> L7: Excalidraw 风格的无限手绘白板，AI 智能体直接在画布上作画。
> L12: 无界白板（boundless）是一个用 Rust + GPUI 写的无限白板：笔迹带压感、图形自带手绘抖动（rough.js 风格）、多页面放映，内置一个 rig 驱动的 AI 智能体——你说"画一份讲递归的 PPT"，它就调用工
> L28: - 基于 rig 的多轮工具调用循环，流式输出，直接操作画布元素

## 星数曲线

```mermaid
xychart-beta
    title "tsingliuwin/boundless 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-23", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-03 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7855f07e0490` · [字段定义](../../DATASET.md)*
