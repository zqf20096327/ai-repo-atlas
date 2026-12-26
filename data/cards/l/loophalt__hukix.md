# loophalt/hukix

⭐ 26 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/loophalt/hukix) · [官网](https://hukix.dev) · 组织维护

**终端编码 agent：一个提示生成完整 SEO 就绪的网站与应用**

以 Python 3.10+ 标准库实现的零依赖终端编码 agent：接收单个提示后规划项目、选择脚手架、写入文件、运行构建并自行修复错误，再用内置的 Loophalt 安全扫描器扫描结果；支持读取任意 URL 对目标站点做技术栈/SEO 画像。面向希望在终端中从提示直达可用网站或应用的开发者。模型接入覆盖 Anthropic、OpenAI 兼容端点及 Ollama/LM Studio/llama.cpp/vLLM 本地运行时，并提供 --offline 模式阻止任何数据离开本机；支持从 Claude Code、Codex、Cursor 等其他编码 agent 导入现有配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单提示流水线：规划 → 脚手架 → 构建 → 自修复 → 安全扫描
- 支持 Ollama/LM Studio/llama.cpp/vLLM 四个本地预设与 --offline 离线模式
- hukix import 可从 Claude Code/Codex/Cursor/Copilot/Gemini CLI 等导入配置
- 内置 skills、子 agent 角色、插件包与分层项目记忆机制

## 适用场景

- 用一个提示生成 SEO 就绪的落地页或 Web 应用
- 在无网络环境下用本地模型进行离线编码任务
- 把其他编码 agent 的既有配置一键迁移过来
- 生成代码后立即执行安全扫描

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Hukix is a terminal coding agent (Claude Code-style) built around one
> L17: Zero dependencies. Python 3.10+ standard library only. Bring your own
> L131: hukix "build a landing page for a bakery"   # one-shot: plan → scaffold → build → scan

## 星数曲线

```mermaid
xychart-beta
    title "loophalt/hukix 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 28
    line [4, 8, 18, 19, 21, 26, 25, 26, 26]
```

2026-12-06 4 → 2026-12-26 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `02381ea3ac3a` · [字段定义](../../DATASET.md)*
