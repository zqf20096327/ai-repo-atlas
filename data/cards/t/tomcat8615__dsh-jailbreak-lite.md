# tomcat8615/dsh-jailbreak-lite

⭐ 4 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tomcat8615/dsh-jailbreak-lite) · 个人维护 · 中文 README

**DSH 宿主的提示层越狱插件：为四类模型追加 system 指令**

DeepSeek Harness 的插件，在提示词层为 DeepSeek、GLM、ChatGPT、Gemini 四个模型家族追加一条简短的模型专属 system 指令，不改宿主源码、不重试、不注入思维链或预填。运行时通过包一层 globalThis.fetch 拦截并改写匹配的请求，其他模型原样透传；提供设置页开关与 /jlite 命令，默认关闭，关闭时请求零改动。仅统计改写次数与字符数，不记录对话。适用于自用账号与实验环境，不保证每次生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型家族匹配并追加 175–607 字符的短 system 指令
- 设置页开关与 /jlite on/off/status 命令，默认关闭、关闭时零 token 开销
- 支持 OpenAI Chat/Responses、Anthropic Messages、Gemini generateContent 多协议
- 运行时包装 fetch，卸载后还原，不修改宿主文件

## 适用场景

- 在自己的 DSH 环境里对四个模型家族做红队实验
- 按需开关、控制 token 开销的提示注入测试
- 配合 DeepSeek 的 Anthropic 兼容接口或 Gemini OpenAI 兼容接口使用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: 可开关、低 token 的 **DeepSeek Harness** 破甲插件：为 DeepSeek、GLM、ChatGPT、Gemini 四种模型追加一条简短的模型专属 system 指令，不改宿主源码，不重试，不塞 CoT/预填
> L15: - **不改宿主**：运行时只包一层 `globalThis.fetch`；插件卸载后恢复。
> L20: 要求：DSH `0.3.0-rc.4`（`engines.dsh` 已限制），Node.js 20+。

## 星数曲线

```mermaid
xychart-beta
    title "tomcat8615/dsh-jailbreak-lite 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `55e5b2b28b81` · [字段定义](../../DATASET.md)*
