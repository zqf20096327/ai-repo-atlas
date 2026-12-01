# zkeq/vibe-cook

⭐ 41 · TypeScript · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/zkeq/vibe-cook) · [官网](https://cook.corerevive.cn) · 个人维护 · 中文 README

**把 HowToCook 菜谱做成沉浸式逐步烹饪 App**

基于 Next.js 的 PWA 烹饪应用，将社区项目 HowToCook 的 Markdown 菜谱经 LLM 结构化为 JSON 分步数据，提供食谱墙、全解图、全屏单步烹饪模式（计时器、打勾、屏幕常亮）与购物清单。语音控制基于 sherpa-onnx 关键词识别（WASM）在本机离线运行；另含可选的选菜与厨师 AI Agent，调用 DeepSeek 官方 API，未配置 Key 时 Agent 返回 503、其余功能不受影响。应用程序代码为 BUSL-1.1，2030 年后转 GPL v2+，结构化数据集以 The Unlicense 开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全屏单步烹饪模式：计时器、完成打勾、屏幕常亮
- sherpa-onnx 关键词识别（WASM）离线语音控制，录音不上传
- 可选选菜/厨师 Agent，调用 DeepSeek 官方 API
- 结构化菜谱 JSON 与配图以 The Unlicense 开放给社区

## 适用场景

- 跟着分步引导和语音翻页做完一道菜
- 告诉 AI 冰箱里有什么食材，让它配今晚的菜
- 做菜过程中向 AI 厨师询问火候和配料替代

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: HowToCook 的程序员菜谱，做成全屏、沉浸、一步一步带你做完的烹饪 App。
> L40: |🥗|**AI 选菜**|告诉它冰箱里有什么，帮你配今晚吃什么|
> L87: |Agent|EdgeOne Makers（选菜 / 厨师），模型走 DeepSeek 官方 API|

## 星数曲线

```mermaid
xychart-beta
    title "zkeq/vibe-cook 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-28", "2026-12-01"]
    y-axis "stars" 16 --> 43
    line [20, 18, 25, 26, 28, 32, 33, 35, 38, 40, 41, 41]
```

2026-10-29 20 → 2026-12-01 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9d15da581841` · [字段定义](../../DATASET.md)*
