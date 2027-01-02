# ivostoykov/localAI

⭐ 33 · JavaScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ivostoykov/localAI) · 个人维护

**为 Chrome/Firefox 添加 Ollama 聊天侧边栏的浏览器扩展**

浏览器扩展，在 Chrome 与 Firefox 中提供聊天侧边栏，接入本机或云端的 Ollama，可针对当前页面、选中文本或图像提问，无需在窗口间复制文本。会话、自定义提示词、技能与脚本存储在浏览器本地，提供会话管理、图片附加、网页搜索与链接读取审批、MCP 服务器连接、Markdown 复制与导入导出备份。可选决策模型要求 Ollama 0.40.6 以上；LM Studio 与 llamafile 不兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天侧边栏读取当前页面、选中文本或可见区域图像
- 本地端点从 /api/tags 加载模型，云端模型经 ollama.com API 获取
- 网页搜索与链接读取需用户逐次或常允批准
- 支持自定义提示词、技能、脚本及 MCP 服务器连接

## 适用场景

- 阅读网页时就地提问、总结当前标签页内容
- 让模型读取并解读链接页面
- 为常用任务保存可复用的提示词与技能
- 通过 MCP 服务器为对话接入工具

## 场景标签

`聊天机器人` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: localAI is a browser extension for Chrome and Firefox that adds a chat sidebar for Ollama. Ask about the page you're
> L13: With a local model, your prompts and page text are processed on your own computer. You choose the model, and web se
> L37: Install the browser extension and choose how to reach Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "ivostoykov/localAI 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-31 33 → 2027-01-02 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d35714c2ce40` · [字段定义](../../DATASET.md)*
