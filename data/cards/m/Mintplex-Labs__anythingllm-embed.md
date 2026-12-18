# Mintplex-Labs/anythingllm-embed

⭐ 197 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Mintplex-Labs/anythingllm-embed) · [官网](https://anythingllm.com) · 组织维护

**把 AnythingLLM 工作区嵌入网站的开源聊天气泡组件**

AnythingLLM 主应用的子模块，提供嵌入式聊天组件的源码：通过 `<script>` 标签把工作区及其嵌入知识库以聊天气泡形式暴露到任意网站或 HTML 页面。安全机制包括随机会话 ID、隐藏上下文片段、可限制嵌入总量与每会话聊天数。开发者用 yarn 启动 3080 端口的开发页面，在布局画廊中调试位置、颜色、白标、窗口尺寸等 30 余项 data-* 配置项，构建后可自行托管脚本。官方提醒核心团队已随主应用发布预构建版本，仅当需要自定义组件时才在此仓库工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `<script>` 标签一行式嵌入，暴露工作区与嵌入知识库
- 30 余项 data-* 配置：模型/温度/系统提示覆盖、多语言、样式与行为
- 多会话管理、可展示思维过程、支持邮件入口等行为开关
- 随机会话 ID 与聊天数量限制等安全机制

## 适用场景

- 给已有 AnythingLLM 工作区做一个可嵌入官网的客服聊天窗
- 定制品牌化的聊天气泡样式与欢迎语
- 限制访客聊天次数以防止模型调用被滥用

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: **This is a submodule of AnythingLLM - the all-in-one AI Application**
> L12: This folder of AnythingLLM contains the source code for how the embedded version of AnythingLLM works to provide a 
> L14: The AnythingLLM Embedded chat widget allows you to expose a workspace and its embedded knowledge base as a chat bub

## 星数曲线

```mermaid
xychart-beta
    title "Mintplex-Labs/anythingllm-embed 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 189 --> 198
    line [190, 191, 192, 193, 195, 194, 195, 196, 197, 197]
```

2026-11-19 190 → 2026-12-18 197（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7ed7c54ad148` · [字段定义](../../DATASET.md)*
