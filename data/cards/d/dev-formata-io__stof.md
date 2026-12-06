# dev-formata-io/stof

⭐ 68 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/dev-formata-io/stof) · [官网](https://stof.dev) · 个人维护

**给开发者一个数据与逻辑同文档的沙箱 DSL，AI 按需补全函数体**

Stof 是一种数据与逻辑共存于单一文档的 DSL 及其多语言运行时：文档可在 Rust、JavaScript/TypeScript、Python 中进程内沙箱执行，支持从 JSON/YAML/TOML/CSV 等格式解析、合并、导出，可序列化为二进制在主机间传输。其 Intent Programming 机制允许函数只声明意图，首次调用时由模型生成函数体并通过示例/检查验证后固化，此后调用为纯代码；模型生成的代码默认运行在无网络、无文件访问、带时间与内存限制的沙箱中，并可被 seal 封锁。提供 npm/cargo/pip 安装与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- intent 函数首调用由模型生成、测试并固化，后续调用不再调用模型
- 模型生成代码默认沙箱化：无文件/网络/env，带时间与内存上限
- 文档即堆：可二进制序列化并在主机间迁移、结果一致
- 同时提供 Rust、JavaScript/TypeScript、Python 嵌入库与 CLI

## 适用场景

- 在应用内嵌一段带逻辑的数据文档并在沙箱中执行
- 为每个用户/账号在运行时生成个性化页面或逻辑
- 跨服务传输携带逻辑的数据包，在远端沙箱执行
- 让模型按意图补全函数体并用测试约束产出

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L21: AI writes the function body to satisfy the intent as it runs. The first call has a model write it, test it, and kee
> L36: Stof is data with its logic inside (everything-as-data), and it goes where JSON already does: into your TypeScript,
> L91: Every doc is its own sandbox, personalized at runtime, for AI-driven interfaces and a lot more.

## 星数曲线

```mermaid
xychart-beta
    title "dev-formata-io/stof 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-06"]
    y-axis "stars" 62 --> 69
    line [63, 64, 65, 66, 67, 68, 68]
```

2026-11-06 63 → 2026-12-06 68（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `26c6866ce493` · [字段定义](../../DATASET.md)*
