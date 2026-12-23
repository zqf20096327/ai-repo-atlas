# AlberonyReis/ia-proxy

⭐ 4 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AlberonyReis/ia-proxy) · 个人维护

**聚合免费 LLM 服务的本地 OpenAI 兼容代理，供编程 agent 使用且不暴露密钥**

单文件、仅用 Python 标准库实现的代理服务器，将 Groq、Gemini、OpenRouter(:free)、NVIDIA NIM 等免费套餐服务聚合到一个 OpenAI 格式端点（默认 127.0.0.1:4010/v1），支持 /v1/models 与 /v1/chat/completions 含流式输出。别名机制按顺序尝试模型列表，遇 429、5xx 或配额耗尽自动切换下一模型并按 Retry-After 休整。密钥存于仅 root 可读的 /etc/ia-proxy/，由 systemd LoadCredential 交付给 DynamicUser 运行的进程，响应中泄露的密钥会被替换。安装面向带 systemd 的 Linux。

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

- 单文件、仅 Python 标准库实现
- OpenAI 兼容端点，支持流式与 auto/ 别名自动切换
- 密钥通过 systemd LoadCredential/DynamicUser 隔离，不暴露给 agent
- 识别 OpenRouter 日配额与 Gemini 每小时跳过规则，屏蔽付费字段与超额 max_tokens

## 适用场景

- 在家里服务器上运行 opencode/Aider/Continue 等编程 agent 使用免费模型
- 不让 agent 读取或外传 API 密钥
- 在多个免费模型的速率限制之间自动轮换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Um proxy pequeno (um arquivo, só biblioteca padrão do Python) que junta vários fornecedores de IA com **plano gráti
> L24: - **Um endereço, vários fornecedores:** `http://127.0.0.1:4010/v1`, formato compatível com OpenAI
> L42: 2. O systemd entrega esses arquivos ao proxy (`LoadCredential`), que roda com um **usuário temporário**

## 星数曲线

```mermaid
xychart-beta
    title "AlberonyReis/ia-proxy 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `311fc6ee4320` · [字段定义](../../DATASET.md)*
