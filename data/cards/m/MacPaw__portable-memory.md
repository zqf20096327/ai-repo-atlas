# MacPaw/portable-memory

⭐ 10 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MacPaw/portable-memory) · [官网](https://research.macpaw.com/publications/portable-memory) · 组织维护

**跨厂商可携带的开放 AI 记忆格式与协议（含 Python SDK）**

MacPaw 提出的开放记忆格式：`.mem` 包由 JSONL 文件 + manifest + 校验和构成，本地即可读取、验证、传输与合并。配套 Python 参考实现 `PortableMemoryStore`，子类化接入自有存储；内置 mem0/ChatGPT/Claude/Open Memory Protocol 适配器做双向导入导出。核心机制是可验证删除——tombstone 先于新增应用、携带 proof-of-reach；另提供 L0–L3 一致性分级与 Ed25519 可选签名。核心仅依赖标准库，需 CPython 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `.mem` 包为纯 JSONL+manifest+校验和，无服务器即可读取验证
- tombstone 优先导入与 proof-of-reach 的可验证删除机制（L2 徽章门槛）
- 未知字段/记录以 `ext` 与 passthrough 无损往返（格式 1.2）
- 提供 Python 与 Swift 两个参考实现，输出字节一致包

## 适用场景

- 从 ChatGPT/Claude/Gemini 导出记忆并本地留存、合并、验证
- 跨助手或设备迁移个人 AI 记忆而不丢上下文
- 按 GDPR/EU AI Act 擦除要求提供删除证明与审计痕迹
- 为自有记忆存储实现该开放格式以参与互通

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open, vendor-neutral format and protocol for carrying AI memory across apps, devices, and vendors — losslessly,
> L29: > **This is the Python reference SDK.** The format itself is language-neutral (see `Spec/` + `Schemas/`). Its sibli
> L63: The format is a `.mem` bundle; the protocol is one Python class you subclass.

## 星数曲线

```mermaid
xychart-beta
    title "MacPaw/portable-memory 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `51e5b1a55010` · [字段定义](../../DATASET.md)*
