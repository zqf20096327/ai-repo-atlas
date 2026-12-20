# yyu0310/cc-to-antigravity-cli-bridge

⭐ 29 · Shell · MIT · 推送 2026-12-02 · [GitHub](https://github.com/yyu0310/cc-to-antigravity-cli-bridge) · 个人维护 · 中文 README

**让 Claude Code 驱动 Antigravity CLI（agy）的桥接工具**

一套脚本与说明，用于从 Claude Code 调用 Google Antigravity CLI（agy）：通过 `agy -p` 以订阅额度执行单次研究与辅助调用，共享同一份系统提示（将 AGENTS.md 符号链接到 CLAUDE.md），并可选套用 research-prefix.md 前缀以获得多角度检索、注明日期来源的决策优先式回答。安装需先装 agy CLI 并登录 Google 账号；不含记忆同步或 hook 适配等深度集成。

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

- scripts/ccagy.sh：加 research 前缀并在干净 cwd 运行 agy -p
- 通过符号链接 AGENTS.md ↔ CLAUDE.md 共享系统提示
- ccagy.sh 每次运行读取 agy models 自动选择模型
- 反爬页面上 Gemini 通道与 Claude 搜索双轨对照

## 适用场景

- 在终端里用已订阅的 Gemini 额度做一次性研究查询
- 用 Gemini 作为 Claude 回答的第二意见交叉核对
- 让两个 CLI 工具共用同一份系统提示文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # Claude Code to Antigravity CLI (agy) bridge
> L7: Drive Google's Antigravity CLI (`agy`) from Claude Code: use your Gemini subscription for search and model work that
> L9: Replaces claude-code-antigravity-ide-bridge, which is now archived. Third in the CC harness bridge series (Grok, Cod

## 星数曲线

```mermaid
xychart-beta
    title "yyu0310/cc-to-antigravity-cli-bridge 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-20"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-21 28 → 2026-12-20 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eb0c30e78596` · [字段定义](../../DATASET.md)*
