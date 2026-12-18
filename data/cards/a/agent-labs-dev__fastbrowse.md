# agent-labs-dev/fastbrowse

⭐ 238 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**开发者可自托管的浏览器 agent：页面控件驱动、逐句引用出处的任务执行**

以 Python 库、CLI、Node/Go SDK、MCP server 与 Electron 桌面应用形态提供的浏览器 agent：把页面索引为编号控件交给 LLM 选择动作（无可维护选择器），回答中每条声明附页面原文引用与定位链接；提交、支付、删除等不可逆动作与密钥输入由代码门控，支持步骤/时间/金额限额。默认经 OpenRouter 调用模型，也可指向 ollama/lmstudio/vllm 等本地端点免 API key 运行；另有官方托管 Cloud API 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 页面控件编号索引驱动 LLM 选动作，无需选择器维护
- 回答每条声明附页面逐字引用与滚动定位链接
- 不可逆动作与密钥由代码门控，模型仅见密钥名
- CLI/Python/Node/Go SDK/MCP server/桌面应用多接口

## 适用场景

- 让 agent 用自己已登录的 Chrome 完成下单、登录等网页任务
- 要求答案每句话都能回溯到页面原文的网页信息提取
- 本地模型端点下不泄漏数据到云端的浏览器自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L59: |**Keys and billing**|Bring your own model key (`OPENROUTER_API_KEY`), or point both models at local endpoints with
> L117: export FASTBROWSE_LLM_PROVIDER=ollama          # or lmstudio, vllm, custom

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-18"]
    y-axis "stars" 230 --> 239
    line [231, 232, 234, 235, 236, 237, 238, 238]
```

2026-11-19 231 → 2026-12-18 238（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fae16b96fcb3` · [字段定义](../../DATASET.md)*
