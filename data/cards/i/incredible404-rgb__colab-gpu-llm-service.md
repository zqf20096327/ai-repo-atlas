# incredible404-rgb/colab-gpu-llm-service

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-12-29 · [GitHub](https://github.com/incredible404-rgb/colab-gpu-llm-service) · 个人维护 · 中文 README

**在 Google Colab 租 96GB GPU 跑自有大模型的 CLI**

colab-llm 是一个命令行工具，用付费 Colab 算力在 Google Colab 上租用带 96 GB 显存的 G4 机器，下载并加载用户选定的 GGUF 大模型，对外提供固定本机地址的 OpenAI 兼容接口。命令覆盖登录、租机、换模型、定时/闲置释放、费用查询和日志查看，默认闲置 45 分钟自动释放以控制计费。每条命令支持 --json 输出，可克隆进 Claude 技能目录供 agent 调用。需要 Windows 10/11 或 Apple 芯片 Mac 与 uv，且要求账号持续有算力余额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端完成登录、租机、换模型、看花费、释放全流程
- 提供固定地址的 OpenAI 兼容接口（127.0.0.1:3428/v1）
- 支持任意 Hugging Face GGUF 模型链接的查找、添加与移除
- 命令支持 --json 输出与 SKILL.md 技能文件，可交由 agent 操作

## 适用场景

- 在终端里租 Colab GPU 跑自己选的大模型并与 agent 对接
- 按小时估算和控制 Colab 算力单元的花费
- 给本地 agent 配置一个 OpenAI 兼容的模型后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **从 1.5 起，这个项目就是一个命令：`colab-llm`。** 它在 Google Colab 租一张 96 GB 显存的 GPU，跑你选的大模型。登录、租机器、加载和换模型、看花费、决定留多久、释放，都在终端里完成。可以自
> L16: 模型跑起来以后，在这台电脑上的地址固定是 `http://127.0.0.1:3428`。浏览器打开就能对话，`/v1` 是 OpenAI 兼容接口。以后换机器、换模型，地址不变。
> L85: 每条命令都能加 `--json`：标准输出只有一个 JSON 对象，过程写到标准错误，失败时带 `code` 和 `error`。退出码 0 成功，1 失败，2 用法不对，3 需要本人登录，4 Colab 没有空位。命令从不停下来

## 星数曲线

```mermaid
xychart-beta
    title "incredible404-rgb/colab-gpu-llm-service 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `74e505369958` · [字段定义](../../DATASET.md)*
