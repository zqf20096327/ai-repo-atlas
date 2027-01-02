# Staks-sor/qwen_free_cli

⭐ 32 · Python · 推送 2026-12-28 · [GitHub](https://github.com/Staks-sor/qwen_free_cli) · [官网](https://stas-sor.ru/) · 个人维护

**在任意项目中通过 OpenAI 兼容 API 运行 Qwen Code CLI 的模板**

一个最小化模板仓库：将 qwen_free_cli 目录复制进任意项目后，通过 shell 脚本以 --auth-type openai 方式启动 Qwen Code CLI 编码代理，从 credentials.json 读取 access token 连接指定的 OpenAI 兼容 endpoint，代理可读取和修改父项目文件。README 覆盖 GitHub 克隆、npm 安装 CLI、Python venv 依赖、token 配置、交互式与 one-shot 运行、PyCharm/VS Code 集成及常见错误排查。由 Python/Telegram 机器人开发者个人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 shell 脚本以 OpenAI 兼容 API 方式启动 Qwen Code CLI
- token 存放于 credentials.json 并经 .gitignore 排除
- 支持交互式与 one-shot 两种运行模式
- 含用于 API 连通性检查的 Python 聊天脚本

## 适用场景

- 在自己的项目中快速接入 Qwen Code 编码代理
- 在 PyCharm/VS Code 内置终端里运行编码代理
- 用自有 OpenAI 兼容 endpoint 的 token 驱动 CLI 编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Минимальный шаблон для запуска `Qwen Code CLI` как coding agent через OpenAI-compatible API.
> L33: `Qwen Code CLI` - это не сама модель. Это терминальный агент для программирования.
> L43:   -> читает и меняет файлы родительского проекта

## 星数曲线

```mermaid
xychart-beta
    title "Staks-sor/qwen_free_cli 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-03 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `82f5109f92ea` · [字段定义](../../DATASET.md)*
