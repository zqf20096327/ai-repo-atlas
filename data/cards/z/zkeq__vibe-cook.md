# zkeq/vibe-cook

⭐ 48 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/zkeq/vibe-cook) · [官网](https://cook.corerevive.cn) · 个人维护 · 中文 README

**面向下厨用户，把 HowToCook 菜谱做成一步步引导的烹饪 App**

基于 HowToCook 社区菜谱的沉浸式烹饪应用：菜谱经 LLM 结构化为 JSON 分步数据并生成配图，前端以全屏单步引导、计时器、完成打勾的方式带领用户完成一道菜。功能含食谱墙浏览搜索、全解图、购物清单份量缩放、基于 sherpa-onnx WASM 的本机离线语音指令控制。AI 部分为可选的选菜与厨师 Agent，走 DeepSeek 官方 API，未配置 Key 时其余功能不受影响。应用代码为 BSL-1.1，生产使用需商业授权，2030 年起转 GPL；菜谱数据集以 The Unlicense 开放。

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

- HowToCook Markdown 经 LLM 结构化为 JSON 分步菜谱并生成配图
- sherpa-onnx 关键词语音控制，WASM 本机运行、离线可用
- AI 选菜与带上下文的 AI 厨师 Agent（可选，DeepSeek API）
- PWA 及 macOS/Windows（MyGo）、Android/iOS（Capacitor）客户端

## 适用场景

- 做饭时全屏单步引导跟做菜谱，手上沾油用语音翻步骤
- 告诉 AI 冰箱里有什么，让它帮忙决定今晚吃什么
- 做菜过程中随时问火候、配料替代等疑问
- 按用餐人数自动缩放份量并生成购物清单

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L40: |🥗|**AI 选菜**|告诉它冰箱里有什么，帮你配今晚吃什么|
> L89: |Agent|EdgeOne Makers（选菜 / 厨师），模型走 DeepSeek 官方 API|
> L152: 3. 重新部署或重启 `makers dev` 生效。没有配 Key 时 Agent 接口会返回 503，前端其余功能不受影响。

## 星数曲线

```mermaid
xychart-beta
    title "zkeq/vibe-cook 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 37 --> 49
    line [38, 40, 41, 42, 43, 45, 46, 45, 47, 48, 48]
```

2026-11-22 38 → 2026-12-21 48（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `95b3e5cbf2b7` · [字段定义](../../DATASET.md)*
