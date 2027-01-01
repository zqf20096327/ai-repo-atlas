# dev-formata-io/stof

⭐ 69 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dev-formata-io/stof) · [官网](https://stof.dev) · 个人维护

**数据与逻辑合一的可运行文档语言，支持 AI 生成函数体**

Stof 是一种将数据与函数放在同一文档中的格式与运行时，可在 Rust、JavaScript/TypeScript、Python 应用内以进程内沙箱方式解析、执行和导出文档，兼容 JSON/YAML/TOML 导入导出。其 intent 编程机制：首次调用时由模型编写并测试函数体，通过后固化为普通代码，之后调用不再经过模型；模型生成的代码默认无文件/网络/环境访问，带时间与内存限制，可 seal 锁定。文档可序列化传输到其他主机运行，提供 npm/cargo/pip 包与 CLI。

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

- intent 函数：首次调用由模型写代码并通过示例/检查后固化，后续调用无模型开销
- 默认沙箱：无文件、网络、环境访问，每次调用有时间（默认 2 分钟）与内存（256 MB）限制
- 文档可打包为二进制跨主机传输，doc 即堆，行为一致
- 提供 TS/Python/Rust 嵌入 SDK、CLI（run/test/包管理/语言服务器）与浏览器 Playground

## 适用场景

- 为不同账号/用户在运行时生成各自的带逻辑文档与界面
- 把带业务逻辑（如定价）的文档发送到边缘节点执行
- 在不迁移现有 JSON 数据的前提下为其添加逻辑与测试
- 让模型生成的代码在受限沙箱中安全运行

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L36: Stof is data with its logic inside (everything-as-data), and it goes where JSON already does: into your TypeScript,
> L21: AI writes the function body to satisfy the intent as it runs. The first call has a model write it, test it, and kee
> L139: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "dev-formata-io/stof 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2027-01-01"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-12-02 67 → 2027-01-01 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `85662f7f91cd` · [字段定义](../../DATASET.md)*
