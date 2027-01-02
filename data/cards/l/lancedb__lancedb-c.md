# lancedb/lancedb-c

⭐ 15 · C++ · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/lancedb/lancedb-c) · 组织维护

**LanceDB 的 C17 FFI 绑定，供 C/C++ 等语言嵌入调用**

通过 C ABI 暴露 LanceDB 能力的 C17 绑定：支持本地嵌入与远程云连接、Arrow C Data/IPC 数据交换、向量/全文/混合检索、标量与向量索引、CRUD 与 merge-insert、分支与历史、表优化。官方发布五个平台的预编译包，使用预编译包无需 Rust 工具链、CMake 或 Arrow C++；也可用 CMake 从源码构建并安装，提供 CMake package 与 pkg-config 文件。1.0 前 C API/ABI 破坏性变更随 minor 版本号递增。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供五个平台（Linux/macOS/Windows，x86_64 与 arm64）的预编译 release 包
- 向量、全文与混合检索及标量/向量索引、CRUD、merge-insert、分支与历史
- 预编译包无需 Rust 工具链、CMake 或 Arrow C++，头文件自带 Arrow C ABI 结构
- 源码安装提供可重定位 CMake package 与 pkg-config 文件

## 适用场景

- 在 C/C++ 程序中嵌入 LanceDB 做向量与混合检索
- 通过 C ABI 从其他语言接入 LanceDB
- 需要无 Rust/CMake 依赖的预编译原生库时直接使用 release 包

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L18: Capabilities include embedded/local and remote/cloud connections, Arrow C Data
> L20: and vector indexes, CRUD and merge-insert, branches and history, and table

## 星数曲线

```mermaid
xychart-beta
    title "lancedb/lancedb-c 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `85a2866dd784` · [字段定义](../../DATASET.md)*
