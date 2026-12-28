# akazah/prompt-anonymizer

⭐ 34 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/akazah/prompt-anonymizer) · [官网](https://akazah.github.io/prompt-anonymizer/) · 个人维护

**发送 LLM 前的本地可逆 PII 匿名化工具**

在提示词离开本机前将其中的个人信息替换为一致标签（如 <人名_1>），LLM 回复返回后用留在本地的映射表还原原值。检测在设备端运行：浏览器用 WebGPU/WASM，Python 端用 Presidio+spaCy，Node 端用 transformers.js。提供浏览器应用、桌面应用（Tauri 2）、Chrome 扩展、Python/Node CLI、React/Vue 组件、OpenAI 兼容本地代理、MCP 服务器及 CI/pre-commit 的 scan 门禁。支持 10 种语言，默认仅启用 en/ja，其余需 opt-in。README 明确说明检测为 best-effort，scan 只兜底明显泄露。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可逆匿名化：一致标签替换，映射表永不离机，回复后还原
- 多形态分发：浏览器/桌面/Chrome 扩展/CLI/组件/本地代理/MCP 服务器
- scan 门禁用于 git hook 与 CI，输出 file:line:col 与实体类型，不打印匹配文本
- 注册表驱动的 10 语言支持，含日本 My Number 校验位等本地化识别器

## 适用场景

- 团队要求不粘贴客户数据进 LLM，但需要自动兜底检查
- 通过 OpenAI 兼容代理在请求出口处自动掩码 PII
- 在 CI/pre-commit 中拦截含 PII 的提交

## 场景标签

 · 领域:LLM 隐私/数据安全工具

## 证据(README 行号)

> L18: it runs **on your machine** and catches that PII **before** the text leaves,
> L47: Detection runs on-device (WebGPU / WASM in the browser, spaCy or local
> L78: |**Python / CLI**|`pip install prompt-anonymizer`|Presidio + spaCy. See Quickstart below.|

## 星数曲线

```mermaid
xychart-beta
    title "akazah/prompt-anonymizer 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-28"]
    y-axis "stars" 31 --> 35
    line [32, 34, 34]
```

2026-11-29 32 → 2026-12-28 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4da7db1e3dc2` · [字段定义](../../DATASET.md)*
