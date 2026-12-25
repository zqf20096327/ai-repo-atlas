# Resk-Security/Resk-LLM

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Resk-Security/Resk-LLM) · [官网](https://resk.fr/projects/resk-llm.html) · 组织维护

**LLM API 调用的提示注入防护中间件库**

Python 库，为 LLM API 调用提供安全层：输入时运行 11 类检测器（直接注入、越狱、记忆投毒、目标劫持、数据外泄等），并做输出验证、金丝雀令牌泄漏检测与多轮对话升级追踪。规则集中在可编辑的 patterns.yaml。基础安装仅依赖 pyyaml，可选安装 OpenAI 包装器与 FastAPI 中间件扩展；另提供与已归档的 LLM Guard 兼容的迁移 shim 和 CLI 扫描命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入时运行 11 类专用检测器（模式、行为、语义、结构）
- 规则集中于可编辑的 patterns.yaml，无需改代码
- 提供 FastAPI 中间件与 OpenAI 客户端包装集成
- 为已归档的 LLM Guard 提供同签名兼容层

## 适用场景

- 为 LLM API 服务加上提示注入防护中间件
- 在用户输入到达模型前拦截注入与越狱尝试
- 从 LLM Guard 迁移扫描器接口
- 通过金丝雀令牌检测上下文数据泄漏

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: > Stops prompt injections before they reach your LLM — in one line.
> L69: Most LLM security tools inspect prompts with keyword filters or moderate outputs **after** generation — too late. R
> L91: - **Integrations**: FastAPI middleware, OpenAI client wrapper, resk-logits generation-time shadow ban, multi-turn `

## 星数曲线

```mermaid
xychart-beta
    title "Resk-Security/Resk-LLM 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-26 21 → 2026-12-25 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cc6496f471c8` · [字段定义](../../DATASET.md)*
