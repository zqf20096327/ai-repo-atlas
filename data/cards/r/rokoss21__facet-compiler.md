# rokoss21/facet-compiler

⭐ 131 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/rokoss21/facet-compiler) · [官网](https://rokoss21.github.io/facet-compiler/) · 个人维护

**给开发者的 FACET 契约编译器：在请求到达模型前构建与校验**

Rust 编写的 CLI 工具 facet-fct，读取 .facet 契约与类型化输入，输出 Canonical JSON（有序消息、被许可的工具 schema 与元数据），供 CI 检查后交给用户自己的 provider 适配器。提供类型校验（错误码如 F453）、工具暴露策略控制、录制操作的离线回放与检查点，全程无需 API key。通过 cargo 从 master 安装或下载 v0.1.4 预编译二进制（Linux/macOS/Windows）。README 明确其不保证模型响应真实性，授权与业务检查保留在宿主侧。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 契约编译为 Canonical JSON：有序消息、许可工具 schema 与元数据
- 类型化输入校验，请求发出前即报错（如 F453）
- 工具访问策略控制与录制操作离线回放
- 提供语言版本选择：默认 FACET 2.1.3 与可选 preview 2.2.0-alpha.11

## 适用场景

- 在 CI 中检查 AI 请求的结构后再发给模型
- 用契约约束工具的暴露与调用权限
- 离线回放录制的对话来调查失败原因
- 用本地 mock 测试契约而无需 provider 账户

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Build and test an AI request before it reaches a model.** The Rust CLI
> L10: `facet-fct` turns a `.facet` contract and typed inputs into Canonical JSON:
> L138: FACET controls request construction and guarded operations within the host.

## 星数曲线

```mermaid
xychart-beta
    title "rokoss21/facet-compiler 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 130 --> 132
    line [131, 131]
```

2026-12-02 131 → 2026-12-31 131（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3dd86cd059ba` · [字段定义](../../DATASET.md)*
