# ck526438-lgtm/k-deck

⭐ 3 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/ck526438-lgtm/k-deck) · 个人维护

**Kali 终端内的渗透测试 AI 助手，命令提议需人工确认**

单文件 Python 编写的 Kali 终端渗透测试助手，零 pip 依赖（仅 stdlib）。支持本地 Ollama、OpenAI 兼容 API 与 Anthropic API 三类后端，自动检测可用后端。工作流：按 6 个 preset（Recon/Web/Wi-Fi/Exploit/后渗透/报告）提问，模型流式回复，从中提取 bash 命令块并提议执行（exec/copy/ignore），破坏性命令强制输入 OUI 确认；命令输出可回注入上下文继续分析。API 密钥写入本地配置文件或取自环境变量，不硬编码。面向 Kali Linux 用户，提供安装脚本与非交互管道模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 Python，零 pip 依赖（仅 stdlib）
- 本地 Ollama 离线运行，自动检测后端，也支持 OpenAI/Anthropic API
- shell 命令先提议后执行，破坏性命令需输入 OUI 确认
- 6 个渗透测试 preset 与 /run、/explique 等斜杠命令，输出回注入上下文

## 适用场景

- 在 Kali 终端里用自然语言生成并确认执行侦察/利用命令
- 离线环境下用本地 Ollama 做渗透辅助分析
- 把 nmap 等工具输出通过管道交给助手解读
- 生成渗透测试报告段落

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Un assistant de pentest qui tourne **dans le terminal**, en un seul fichier Python,
> L12: **sans aucune dépendance pip** (stdlib uniquement). Il parle Ollama en local, les API
> L13: compatibles OpenAI et l'API Anthropic, et il **propose les commandes shell avant de les

## 星数曲线

```mermaid
xychart-beta
    title "ck526438-lgtm/k-deck 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5b3f92db706c` · [字段定义](../../DATASET.md)*
