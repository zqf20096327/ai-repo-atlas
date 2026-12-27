# saadkamal/opensky

⭐ 8,778 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/saadkamal/opensky) · [官网](https://saadkamal.github.io/opensky/) · 个人维护

**跨平台开源桌面 AI 代理：语音/文字控制电脑操作**

Electron 桌面代理，覆盖 macOS/Windows/Linux，通过语音或文字指示其打开应用、定位按钮、点击、滚动与输入。提供四种 AI 接入方式：ChatGPT 账号登录、本机私有模型、自有 API key（OpenAI/Google/OpenRouter 等）、自建服务器（Ollama/vLLM 等兼容 OpenAI API 的端点）。语音识别默认本地执行；操作前对发送、购买、删除等动作弹窗确认；内置编号选控、工作流录制、多显示器与多语言界面支持。提供签名安装包，应用自更新。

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

- 语音/文字驱动桌面操作：打开应用、定位按钮、点击、滚动、输入
- 四种模型接入：ChatGPT 登录、本机模型、API key、自建 OpenAI 兼容服务器
- 语音识别默认本地执行，本机模式数据不离开电脑
- 敏感操作前确认机制，支持编号选控与工作流保存

## 适用场景

- 用语音让电脑代我完成购物页面查找与点击
- 无账号无 key 时用本地模型离线控制桌面
- 把每日重复的页面搜索操作保存为工作流复用

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can ope
> L64: |**Use ChatGPT**|Sign in with the account you have. Requests count toward your plan. Best for most people.|
> L67: |**Connect your own server**|Enter the address of Ollama, MonstarX Studio, LM Studio, vLLM, Azure OpenAI or anythin

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/opensky 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 9621
    line [345, 1321, 4598, 5569, 6105, 6524, 7045, 7402, 7817, 8107, 8474, 8778]
```

2026-12-16 345 → 2026-12-27 8,778（+8,433）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3421fbcb512a` · [字段定义](../../DATASET.md)*
