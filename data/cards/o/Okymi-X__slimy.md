# Okymi-X/slimy

⭐ 3 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Okymi-X/slimy) · [官网](https://slimy.okymi.org) · 个人维护

**可接入任意模型的软体桌面果冻宠物，性格与基因随相处演化**

用 Rust 与 Tauri 构建的桌面陪伴宠物：软体物理（恒定体积点环）经 WebAssembly 在页面中模拟，WebGL2 果冻着色器渲染。LLM 作为可插拔的"大脑"驱动聊天（文字与麦克风输入）、主动提问与记忆；支持 25 个基因的夜间演化、好感/信任关系状态、MCP 工具（需气泡内 Yes/No 确认）、用户自写 Markdown 技能、本地 Whisper 语音识别与 Kokoro 语音合成。权限默认全部拒绝、限时授予并有访问日志。目前无安装包，仅可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个模型提供方（含 Groq、Ollama、自定义 OpenAI 兼容地址）与备用切换提供方
- 软体物理经 WebAssembly 运行于页面，WebGL2 果冻着色器渲染
- 25 基因基因组夜间演化（每基因每晚最多移动 0.03，OKLCH 配色规则）
- 本地语音：Whisper 语音识别与 Kokoro 语音合成，经 sherpa-onnx 本机运行

## 适用场景

- 在桌面养一只可对话、会记仇与撒娇的软体宠物
- 接入 Ollama 让聊天与语音全部留在本机
- 为宠物声明 MCP 服务器并在确认后调用工具
- 通过每日互动让宠物的外观与性格基因逐渐演化

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: Chat. Type or use the microphone, and the answer appears above its head.
> L38: - Brain: 9 providers (Groq, OpenAI, Anthropic, DeepSeek, OpenRouter, xAI, Amazon Bedrock, Ollama, and a custom Open
> L96: 3. Right click the slime and open the Brain panel. Pick a provider and paste an API key. Groq is the default; Ollam

## 星数曲线

```mermaid
xychart-beta
    title "Okymi-X/slimy 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fed96f43a806` · [字段定义](../../DATASET.md)*
