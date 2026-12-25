# vaddisrinivas/gtabs

⭐ 20 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/vaddisrinivas/gtabs) · 个人维护

**用任意 LLM 自动分组的 Chrome 标签页管理扩展**

Chrome 扩展，调用用户配置的 LLM 将窗口内标签页按主题归入彩色分组。内置学习机制：记录域名与分组的加权亲和（14 天半衰期衰减）、用户更正与拒绝记忆、共现模式挖掘；支持域名硬规则与零 LLM 快速路由以减少 API 调用，提供定时重组、分组钉住、漂移检测、合并/拆分建议与撤销。默认使用 Chrome 内置 Gemini Nano（免 key 本地推理），不可用时引导切换 Groq 免费通道。通过 Releases zip 加载或源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 7 家 LLM 接入，含本地 Ollama 与 Chrome 内置 Gemini Nano（默认）
- 更正/拒绝学习信号与 14 天衰减的域名亲和权重
- 域名规则与零 LLM 快速路由可完全跳过 API 调用
- 定时重组、分组漂移检测与合并/拆分建议

## 适用场景

- 一键把几十个杂乱标签页按主题归组
- 无需 API key 用 Chrome 本地模型离线整理标签
- 通过域名规则让 GitHub 等固定归入工作分组

## 场景标签

 · 领域:效率工具/浏览器扩展

## 证据(README 行号)

> L5:  gTabs uses any LLM to intelligently organize your Chrome tabs into color-coded groups.
> L95: Chrome AI runs Gemini Nano directly inside Chrome — no API key, no account, no cost, no data leaving your machine. 
> L88: |**Ollama**|Free (local)|Install — no key needed|

## 星数曲线

```mermaid
xychart-beta
    title "vaddisrinivas/gtabs 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-14", "2026-12-22", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-26 18 → 2026-12-25 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `04c0e45ab306` · [字段定义](../../DATASET.md)*
