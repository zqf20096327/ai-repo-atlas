# Manina-AI/manina

⭐ 330 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**让 AI agent 控制真实 iPhone/Android 的手机操作 CLI**

在 Windows/macOS/Linux 上运行的 CLI，通过 H.264 视频流读取手机屏幕（iPhone 走 AirPlay 镜像，Android 走 adb/scrcpy），并用自研 phone-use 模型定位点击点、以 UHID 触摸方式操作真机。任务由 Manina 账号托管模型执行并计费，另有开放的 4B grounding 权重可在 transformers/vLLM/llama.cpp/Ollama 运行。提供 Locate HTTP API、`manina skill install`/`manina mcp` 两种方式接入 Claude Code、Codex 等 agent，支持 iOS Simulator 与文件推送。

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

- `manina skill install` 与 `manina mcp` 将手机控制接入 Claude Code、Codex 等 agent
- 自研 Manina-4B 系列模型：开放权重含 GGUF Q4_K_M，ScreenSpot-v2 mobile 96.81%
- iPhone 经 AirPlay 镜像 + 蓝牙配对获取触摸，无需 Mac/越狱/开发者模式
- Locate API：发送截图与文字目标，100~300ms 返回点击坐标

## 适用场景

- 让 Claude Code/Codex 通过自然语言操作我的真实手机完成任务
- 在自动化测试中让 agent 直接点按真机 App
- 批量对比商品价格并代为加购下单
- 自托管 4B 模型做手机/桌面屏幕元素定位

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: No Mac required, no jailbreak, no board: Manina CLI runs on Windows or macOS and drives one real phone or many with 
> L55: |**Coding agents**|`manina skill install` for Claude Code and Codex, or the MCP server `manina mcp`|Varies|
> L64: |**Manina&#8209;4B&#8209;HD&#8209;2.0**|Open-weight 4B grounding model on Qwen3.5-4B, for phone, web and 4K desktop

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cb782bb22dbd` · [字段定义](../../DATASET.md)*
