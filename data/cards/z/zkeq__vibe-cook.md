# zkeq/vibe-cook

⭐ 52 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/zkeq/vibe-cook) · [官网](https://cook.corerevive.cn) · 个人维护 · 中文 README

**把 HowToCook 菜谱做成一步步跟做的烹饪 App**

基于 HowToCook 社区菜谱的烹饪应用：食谱墙浏览、全屏单步烹饪引导、计时器、购物清单与份量缩放。语音控制用 sherpa-onnx 关键词识别在浏览器本机（WASM）离线运行。AI 功能为可选模块：选菜 Agent 根据冰箱食材推荐菜谱，厨师 Agent 在烹饪中答疑，二者通过 EdgeOne Makers 运行、调用 DeepSeek 官方 API，未配 Key 时其余功能不受影响。应用代码为 BUSL-1.1，2030 年起转 GPL；菜谱数据集以 The Unlicense 开放。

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

- 全屏单步烹饪模式，含计时器、打勾与屏幕常亮
- sherpa-onnx 关键词识别（WASM）本机离线语音控制
- 选菜 Agent 与带上下文的厨师 Agent（可选，走 DeepSeek API）
- 结构化菜谱 JSON 与配图数据集以 The Unlicense 开放

## 适用场景

- 做饭时全屏单步跟做，不碰屏幕用语音翻步骤
- 告诉 AI 冰箱里有什么食材，让它推荐今晚的菜
- 按人数生成购物清单并自动缩放份量

## 场景标签

 · 领域:生活工具/烹饪

## 证据(README 行号)

> L130: ## 🤖 AI Agent（可选）
> L154: 3. 重新部署或重启 `makers dev` 生效。没有配 Key 时 Agent 接口会返回 503，前端其余功能不受影响。
> L40: |🎙️|**语音控制**|手上有油不用碰屏幕：说「下一步」翻步骤，说「配料表」全屏看用量，默认本机识别|

## 星数曲线

```mermaid
xychart-beta
    title "zkeq/vibe-cook 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 40 --> 53
    line [41, 42, 43, 45, 46, 45, 47, 48, 49, 50, 52]
```

2026-12-01 41 → 2026-12-31 52（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `92ccd3114b73` · [字段定义](../../DATASET.md)*
