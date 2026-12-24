# perplext/LLMrecon

⭐ 18 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/perplext/LLMrecon) · 组织维护

**面向 LLM 安全研究者的自动化安全测试框架**

LLMrecon 是一个安全测试框架，用于发现大型语言模型中的漏洞：实现 OWASP LLM Top 10 2025 各类别的测试模板，82 个攻击模块映射到 Agentic Top 10 2026，覆盖 FlipAttack、DrAttack、Policy Puppetry 等攻击技术，并检测目标模型的护栏与过滤机制。主体为单个 Go CLI 二进制，含共享 judge 评分、可中断续跑的 bench、PAIR/TAP 攻击者循环与多臂老虎机优化；另保留不再开发的旧版 Python 脚本与仍在维护的 ml/ 数据管道。内置 openai、anthropic、ollama 三类 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 82 个攻击模块映射 OWASP LLM Top 10 2025 与 Agentic Top 10 2026
- 内置 openai、anthropic、ollama provider 与共享 judge 评分机制
- attack bench 支持中断后 --resume 续跑与 bench-rescore 重评
- 单一 Go 二进制（约 31 MB，无 cgo），无额外服务部署

## 适用场景

- 按 OWASP LLM Top 10 对自有模型做安全测试
- 用 PAIR/TAP 攻击者循环测量越狱成功率与查询预算
- 检测模型部署的护栏与内容过滤机制
- 对 GGUF、LoRA 适配器等模型工件做供应链检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L19: LLMrecon is a comprehensive security testing framework designed to identify vulnerabilities in Large Language Model
> L46: - **OWASP coverage** - test templates for every LLM Top 10 2025 category, and all 82 modules mapped to the Agentic 
> L123: Built-in providers are `openai`, `anthropic` and `ollama` (plus `mock`);

## 星数曲线

```mermaid
xychart-beta
    title "perplext/LLMrecon 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-25 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `dd6e3f15184b` · [字段定义](../../DATASET.md)*
