# fonoster/answr

⭐ 58 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/fonoster/answr) · [官网](https://fonoster.com) · 组织维护

**语音与聊天 agent 的预编译器和运行时：对话前准备好回复**

Answr 将对话准备工作提前：编译阶段把 YAML agent 定义（prompt、工具、evals）编译为单个 .answr 文件，预先生成并录制回复；运行时用小型本地模型判断意图并回放回复，仅当对话超出预设路径时调用在线 LLM。同一 agent 文件可同时服务聊天与电话语音，对外提供 OpenAI 风格 API（Chat Completions 与 Realtime）。内置 eval 回放脚本对话并报告失败项，提供 answr-fake 脚本模型测试引擎。README 标注项目为实验性，格式与命令可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译时预生成回复，运行时仅超预设路径时调用在线 LLM
- 一个 agent 文件同时支持聊天与电话语音
- OpenAI 风格 API：Chat Completions 与 Realtime
- 内置 eval 脚本回放测试与 answr-fake 脚本模型测试引擎

## 适用场景

- 为客服/预约场景构建语音与聊天一体的 agent
- 以 YAML 定义 agent，无需绘制流程图
- 用本地免费语音（Whisper/Kokoro）离线运行演示
- 用 eval 与 fake 引擎做 agent 回归测试

## 场景标签

`语音 Agent` `Agent 框架` `语音识别` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: Answr prepares your agent's replies before the conversation begins, so it answers fast, in a chat or in a call. An L
> L127: - **The compiler** runs once, before any conversation. It turns your prompt and tools into one `.answr` file: what
> L130:  text or played. A live LLM steps in only when the conversation leaves the map.

## 星数曲线

```mermaid
xychart-beta
    title "fonoster/answr 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 62
    line [12, 14, 37, 53, 57, 58, 58]
```

2026-12-26 12 → 2027-01-02 58（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3f9c44dcbc4a` · [字段定义](../../DATASET.md)*
