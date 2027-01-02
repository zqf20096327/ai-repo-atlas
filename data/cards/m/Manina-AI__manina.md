# Manina-AI/manina

⭐ 332 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**让 AI agent 控制真实 iPhone/Android 手机的 CLI 与手机操作模型**

Manina 是一个运行于 Windows/macOS/Linux 的 CLI，通过 AirPlay 镜像（iPhone）或 adb/scrcpy 视频流（Android）驱动真实手机，屏幕读取为约 40 ms/帧的 H264 视频流，触控通过 UHID 自有触摸屏注入。核心定位模型为自研 Manina-4B 系列（账号托管），另有开放权重的 4B grounding 模型可在 transformers/vLLM/llama.cpp/Ollama/LM Studio 本地运行。提供 Locate HTTP API（按调用计费）、`manina skill install` 与 `manina mcp` 两种接入 agent 的方式，任务按 Manina 账户计费，新账户有注册赠金。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone 经 AirPlay 镜像、蓝牙配对一次即用，无需 Mac/越狱/开发者模式
- Android 屏幕经 scrcpy 服务器的 H264 视频流（约 40 ms/帧）读取
- 开放权重 Manina-4B-HD 模型支持 transformers/vLLM/llama.cpp/Ollama/LM Studio 本地运行
- 通过 `manina skill install` 或 MCP server 接入 Claude Code/Codex 等 agent

## 适用场景

- 用自然语言让 agent 在真机上执行打开设置、比价加购等手机操作
- 对手机截图调用 Locate API 获取元素点击坐标
- 通过 AirPlay/adb 把真机作为 agent 的执行环境
- 在本地用开放权重模型做手机屏幕 grounding

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: No Mac required, no jailbreak, no board: Manina CLI runs on Windows or macOS and drives one real phone or many with 
> L46: Manina looks at a live video of the phone's screen, not at screenshots, and acts with a model trained for phones.
> L55: |**Coding agents**|`manina skill install` for Claude Code and Codex, or the MCP server `manina mcp`|Varies|

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 22 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 362
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292, 296, 301, 306, 309, 310, 313, 321, 327, 330, 330]
```

2026-12-09 3 → 2027-01-02 330（+327）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9cdabbc6e87a` · [字段定义](../../DATASET.md)*
