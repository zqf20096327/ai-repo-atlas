# EschatiaLabs/localdive

⭐ 228 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.mertkayacs.com) · 组织维护

**全本地语音操控电脑的开源助手：听你说并执行任务**

在 macOS、Windows、Linux 上运行的语音计算机使用助手：麦克风持续监听用户指令，语音转写后由决策模型逐动作打分执行点击、输入、滚动、开应用等操作，语言模型生成回复，VoxCPM 等本地语音模型朗读。提供 Do 与 Show me 两种模式，带置信度阈值的安全策略与风险确认、dry-run。四组件（语音/点击器/决策模型/语言模型）均可替换或裁剪，并通过 MCP server 与 Hermes 插件把屏幕、输入、语音工具暴露给其他 agent。依赖 Ollama 运行默认模型档位；Wayland 会话存在输入与捕获限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策模型一次前向读取首 token 概率选择动作，Deixis 视觉定位兜底
- 四组件（语音/点击器/决策模型/语言模型）可替换、可裁剪，全部本地运行
- 提供本地 MCP server 与 Hermes Agent 插件，供其他 agent 调用屏幕与输入工具
- 安全策略：置信度阈值、风险动作确认、--dry-run、JSONL 动作记录

## 适用场景

- 用语音让电脑完成打开网页、点按钮、填表单等桌面操作
- 让助手指出界面控件位置并讲解步骤而不实际点击
- 把本地屏幕、输入、语音能力通过 MCP 接入 Claude Desktop、Cursor 等 agent 客户端
- 离线或隐私敏感环境下运行不需要云端模型的语音助手

## 场景标签

`GUI 自动化` `语音 Agent` `语音识别` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Talk to your computer. It listens, answers and does the task, with local models on your own machine.
> L183: - **Decision loop** picks each action with one forward pass and a probability. The optional brain writes replies, 
> L187: - **MCP** gives other agents local screen, input and voice tools.

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 92 --> 240
    line [104, 228]
```

2026-12-16 104 → 2026-12-17 228（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9344d73747e9` · [字段定义](../../DATASET.md)*
