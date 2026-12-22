# ojessecruz/calmfeed

⭐ 5 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ojessecruz/calmfeed) · 个人维护

**X/Twitter 时间线过滤浏览器扩展：AI 按兴趣隐藏推文**

一个 Chrome/Chromium 浏览器扩展，在 x.com/home 上用 AI 判断每条推文是否匹配用户设定的兴趣并隐藏不相关内容。默认本地推理：Chrome 138+ 使用内置 Gemini Nano，其他 Chromium 浏览器通过 WebLLM/WebGPU 运行 Qwen 2.5（1.5B 或 3B）；也可配置自己的 API key（BYOK）调用云端模型，此时推文分批发送到所选服务商。密钥存于扩展本地存储，出错时推文默认显示。界面支持英语与巴西葡萄牙语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理默认运行，数据不离开设备
- 双引擎自动选择：Gemini Nano 或 WebLLM 运行 Qwen 2.5
- BYOK 支持 Anthropic/Gemini/OpenAI/OpenRouter，密钥仅存本地
- 模型仅输出结构化 JSON，保留/隐藏决策由代码执行

## 适用场景

- 把 X 时间线过滤到只显示自己感兴趣的推文
- 不想把推文数据发送到云端时在浏览器本地运行模型
- 用自己已有的 API key 让云端模型做内容过滤

## 场景标签

 · 领域:浏览器工具/内容过滤

## 证据(README 行号)

> L3: A browser extension that filters your X timeline down to your interests with AI. By default the AI runs **on your co
> L7: Two on-device engines, picked automatically:
> L14: Or **your own API key** (BYOK), chosen in the settings: Anthropic (`claude-haiku-5-5`), Gemini (`gemini-3.5-flash-l

## 星数曲线

```mermaid
xychart-beta
    title "ojessecruz/calmfeed 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-18 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `186ef50952ee` · [字段定义](../../DATASET.md)*
