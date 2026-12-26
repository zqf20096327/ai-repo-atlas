# Kame696/kame-api-rotation-for-agent-zero

⭐ 32 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · [官网](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · 个人维护

**Agent Zero 的免费 API 密钥轮换插件：一密受限自动切换**

以 Agent Zero 插件形式提供的 API 密钥轮换工具：将多个提供商的多个 API 密钥合并为一个密钥池，当某个密钥达到限额或某个模型响应慢/中断时，自动切换到下一个健康密钥或备用模型，并按提供商声明的 retryDelay/Retry-After 安排休眠。提供竞速机制（先返回者胜）、Agent 状态行与只读查询工具、API Rotation 管理界面及 /kame 系列命令。依赖 Agent Zero v1.14+ 或 V2 线，无需额外安装包。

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

- 多密钥合并为一个密钥池，按提供商声明的退避时间休眠被拒密钥
- 竞速机制：回复迟滞/中断时同时请求下一模型，先答者胜
- 面向 Agent 的状态行（约 100 tokens）与只读工具 kame_state
- API Rotation 页面、/kame 命令集与 refusal 记录器

## 适用场景

- 用多个免费密钥（如 Gemini 多项目配额）扩展 Agent Zero 的可用额度
- 某模型经常响应慢或中断时让备用模型自动接管
- 为团队代理配置多提供商密钥并查看每次回答由哪个模型给出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: KAME: API key rotation for Agent Zero
> L3: # 🐢⚡ KAME: free API key rotation for Agent Zero. When one key hits its limit, another answers
> L189: |🤝 **Delegated execution**|Agent Zero makes the call; KAME picks the key and binds to A0's model layer by shape, s

## 星数曲线

```mermaid
xychart-beta
    title "Kame696/kame-api-rotation-for-agent-zero 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-26"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-27 25 → 2026-12-26 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1e31cc6a9d12` · [字段定义](../../DATASET.md)*
