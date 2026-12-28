# Nova-chen151/StarTok

⭐ 3 · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Nova-chen151/StarTok) · 个人维护 · 中文 README

**把 GitHub Stars 变成 LLM 策展的自更新知识地图**

StarTok 通过 GitHub Actions 定期拉取用户的 GitHub Stars，生成单一 README 形式的知识地图：首次运行时用 LLM 构建 Pillars→Modules→Topics 三级分类并生成领域要点，此后每 3 天增量同步，仅对新星标仓库调用 LLM。内置代码发布监视，检查仓库文件树以区分已开源/仅 README 占位状态并在作者放码后自动更新。纯 Python 3.10+ 标准库实现，无 pip 依赖；未配置 API key 时仍可同步日期、检查开源状态与分组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 3 天增量同步，仅对新星标仓库调用 LLM
- 检查文件树与代码量，区分 Open/Pending/Web Only 等开源状态并自动翻转
- 零依赖纯标准库实现，支持无 API key 的 Zero-Key 模式
- 兼容任意 OpenAI 协议端点，支持逗号分隔的模型回退与指数退避重试

## 适用场景

- 整理几百个长期未看的 GitHub Stars，形成分类清晰的研究地图
- 追踪论文仓库是否放出代码，放码自动提醒状态更新
- 用免费 Gemini 或校园网关零成本运行

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L16: **StarTok** turns any GitHub user's Stars into a **living, single-README knowledge map** powered by GitHub Actions 
> L23: - **🪶 Zero Dependencies & Graceful Zero-Key Mode**: Pure Python 3.10+ stdlib (`urllib`, `json`, `re`). Even without

## 星数曲线

```mermaid
xychart-beta
    title "Nova-chen151/StarTok 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `88e037890fc0` · [字段定义](../../DATASET.md)*
