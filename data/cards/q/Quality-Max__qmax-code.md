# Quality-Max/qmax-code

⭐ 14 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Quality-Max/qmax-code) · [官网](https://qualitymax.io/qmax-code) · 组织维护

**面向开发者的开源终端编码代理，将 QA 纳入编码回路**

以单个 Go 二进制分发的终端编码环境：读取、编辑、检索仓库文件，运行白名单命令与测试，并提供 QA 技能目录（diff 风险、密钥、依赖、可访问性等）安装到代理中。推理后端可选 Anthropic/Cerebras 密钥或本地 Ollama，也可通过 /orch 托管 Claude Code、Codex、OpenCode 等 CLI 代理。默认 --local 模式无需账号；连接 QualityMax（可选、通过 MCP）后增加托管浏览器测试、爬取、测试用例管理等。暴露所有 LLM/云 API 出站请求的签名清单。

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

- 单 Go 二进制覆盖 macOS/Linux/Windows 的 Intel 与 ARM，无 Node/Python 依赖
- /orch 统一切换推理后端或托管 Claude Code/Codex/Antigravity/OpenCode
- Exposure Receipts 记录每次 LLM 与云 API 出站请求，遥测默认关闭
- QA 技能目录可通过 /skills install 装入所托管代理

## 适用场景

- 在本地仓库中生成改动并同步生成、运行测试
- 无外网推理需求时用 Ollama 在本机完成编码代理任务
- 将 QA 审查嵌入 PR 之前的开发流程
- 需要托管浏览器端到端测试与测试用例管理时接入 QualityMax

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: **An open-source coding environment built for developers first: your repository, your terminal, your choice of mode
> L23: qmax-code runs against the repository in front of you. It reads, edits, and
> L26: diff, ship. Bring your own inference (Anthropic, Cerebras, or Ollama) or host
> L66: - **One binary.** `curl | bash` installs a single Go executable for macOS,

## 星数曲线

```mermaid
xychart-beta
    title "Quality-Max/qmax-code 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `21209cff3f94` · [字段定义](../../DATASET.md)*
