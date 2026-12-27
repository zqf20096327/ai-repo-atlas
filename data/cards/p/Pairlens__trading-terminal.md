# Pairlens/trading-terminal

⭐ 31 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Pairlens/trading-terminal) · [官网](https://pairlens.finance) · 组织维护

**可对话的交易终端：一个窗口看多市场并让 AI 代为操作**

基于 Tauri 2 与 React 19 的桌面/网页交易终端，聚合加密现货与永续、美股（Alpaca）、预测市场、NFT 与链上代币行情，内置 WebGL2 图表引擎（91 指标、42 画图工具）与 Python 自定义指标。AI 助手提供 117 个工具，可读行情、控图、写策略、回测、部署机器人并在用户确认后下单；推理走用户自有的 OpenRouter/API key/本地模型，请求从设备直达 provider。密钥存于系统钥匙串或浏览器加密库，不经 Pairlens 服务器；支持 PAIRLENS_STANDALONE 完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 助手 117 个工具：读行情、控图、Python 指标、回测、机器人、告警
- 交易提议需用户确认，风控护栏在 AI 之下强制执行
- 支持 OpenRouter/ChatGPT 计划/API key/Ollama 等自有 AI 通道
- 19 个交易所连接器与插件 SDK/Plugin Store/私有 registry

## 适用场景

- 在一个窗口同时盯 BTC、美股与预测市场行情
- 让 AI 助手标注图表指标并起草交易后人工确认
- 用 Python 写自定义指标并在本机实时回测
- 通过插件 SDK 接入自有交易所或数据源

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L31: - **One assistant for the whole terminal.** It opens from one button on every page, sees what you are looking at, a
> L34: - **It runs on the AI you already have.** Sign in with OpenRouter, use your ChatGPT plan in the desktop app, paste 
> L44: - **In your browser, right now.** terminal.pairlens.finance runs the full terminal with nothing to install. On a ph

## 星数曲线

```mermaid
xychart-beta
    title "Pairlens/trading-terminal 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-27"]
    y-axis "stars" 25 --> 32
    line [26, 28, 29, 30, 31, 31]
```

2026-11-28 26 → 2026-12-27 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `daae571c497a` · [字段定义](../../DATASET.md)*
