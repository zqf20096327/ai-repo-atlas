# nika-open/nika

⭐ 102 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/nika-open/nika) · [官网](https://nika.sh) · 组织维护

**把重复 AI 工作固定为可检查、可验证的 .nika 工作流文件**

用 Rust 编写的本地优先工作流引擎，提供 CLI/TUI 会话与 TypeScript SDK。用户用自然语言描述任务，Nika 将其编译为 .nika 工作流文件；运行前 nika check 静态检查行为、工具、成本与安全（如拒绝 lethal trifecta 组合、按目录价格给出花费上限）；运行时可用本地模型或 provider API；每次运行留下哈希链记录并可验证签名。通过安装脚本、Homebrew、npm、Docker 镜像、发布归档或 Nix 安装，Windows 仅支持 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言编译为 .nika 工作流文件，运行前静态检查且不调用模型
- lethal trifecta 安全检查：私有读取+不可信输入+外发同时存在时强制人工确认
- 按模型目录价格预估成本并支持预算上限拒绝启动
- 每次运行生成哈希链记录，nika trace verify 可验证并支持签名

## 适用场景

- 每周固定执行如提取会议行动项等重复 AI 任务并保留为文件
- 在本地模型上离线运行工作流，数据不出机器
- CI 中需要人工审批的发布类工作流，暂停并给出恢复命令
- 审计 AI 工作流执行记录，验证运行未被篡改

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: Nika turns repeatable AI work into a small file you keep. Say what you
> L33: person first. You run it when you decide, with the model you choose, on
> L297: (Ollama, llama.cpp, LM Studio, vLLM) work too: `nika catalog` lists them.

## 星数曲线

```mermaid
xychart-beta
    title "nika-open/nika 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-05", "2026-12-18"]
    y-axis "stars" 99 --> 104
    line [100, 101, 103, 102]
```

2026-11-21 100 → 2026-12-18 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `54965236e6e3` · [字段定义](../../DATASET.md)*
