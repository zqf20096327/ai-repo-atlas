# siriwiz/wizza-engine

⭐ 104 · C++ · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/siriwiz/wizza-engine) · [官网](https://wizzaengine.netlify.app/) · 个人维护

**本地 LLM 推理引擎与桌面端，运行 GGUF 模型**

面向 Windows/Linux 的本地大模型推理引擎，提供桌面聊天窗口、OpenAI 与 Anthropic 兼容 API（默认端口 8090）、Telemetry 面板显示 prefill/decode 速度与空闲显存。内置 AutoTune 对比推理方案并保存选择，支持 Qwen4、Flash Next、Muse、Mistral 系 GGUF 模型的加载与多上下文长度配置，含 DFlash2 草稿加速助手、CPU 视觉编码器与 LAN 密钥接入 OpenCode。引擎源自 Strata v0.2.25（MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AutoTune：对比 Direct 与 Allbits 并按参考答案与速度保存选择
- 提供 OpenAI 与 Anthropic 兼容 API 与本地 Studio 聊天界面
- 支持 GGUF 分片模型加载，兼容已有 Qwen4 模型文件
- Telemetry 显示 prefill/decode 速度与空闲 VRAM

## 适用场景

- 在 RTX 单卡 Windows 机器上本地运行 GGUF 大模型对话
- 通过 OpenAI/Anthropic 兼容 API 接入本地开发工具
- 用监控面板观察推理速度与显存占用

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9:  AutoTune Built in
> L10:  API OpenAI + Anthropic
> L21: Choose a model, start the engine and chat in one window. Open **Telemetry** beside a reply to see prefill speed, de

## 星数曲线

```mermaid
xychart-beta
    title "siriwiz/wizza-engine 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 92
    line [22, 86]
```

2026-12-26 22 → 2026-12-27 86（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d90ced47a266` · [字段定义](../../DATASET.md)*
