# germangb/ai-bindgen

⭐ 125 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/germangb/ai-bindgen) · 个人维护

**编译期调用 LLM API 生成 Rust 代码的过程宏**

一个 Rust 过程宏（procedural macro），在编译时通过 OpenAI 或兼容 API 生成函数代码：将 `#[ai]` 标注在 extern 块上，宏依据函数签名向 API 发送请求并填入实现。需设置 OPENAI_API_KEY 与 OPENAI_API_MODEL 环境变量，可用 OPENAI_API_URL 覆盖默认端点。README 标注该 crate 可能造成危害，需自担风险；并提示 IDE（rust-analyzer）反复展开宏会大量消耗 token，可通过 RUST_AI_BINDGEN_DISABLE 环境变量禁用。以 git 依赖方式引入 Cargo.toml。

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

- 编译期（compile-time）调用 LLM API 生成 Rust 函数实现
- 支持 OpenAI 及兼容 API，可通过 OPENAI_API_URL 自定义端点
- 支持 cargo expand 查看宏展开结果
- 提供 RUST_AI_BINDGEN_DISABLE 环境变量在 IDE 中禁用宏以节省 token

## 适用场景

- 在 Rust 项目里让编译时生成的函数替代手写样板实现
- 接入兼容 OpenAI 的 API 端点做编译期代码生成
- 用 cargo expand 检查 LLM 生成代码的内容

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: This is a procedural macro that generates Rust code at compile-time using the OpenAI (or compatible) API. Simply add
> L15: IDE plugins such as rust-analyzer on VSCodium (or VSCode) are able to analyze source code by compiling the workspac

## 星数曲线

```mermaid
xychart-beta
    title "germangb/ai-bindgen 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 121 --> 126
    line [122, 123, 124, 125, 125]
```

2026-12-04 122 → 2027-01-02 125（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dfb505003c09` · [字段定义](../../DATASET.md)*
