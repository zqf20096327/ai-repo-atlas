# agnsha/om

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/agnsha/om) · [官网](https://om-lang.pages.dev) · 个人维护

**为 AI agent 编写代码而设计的系统级编程语言与编译器**

Om 是一门编译为原生代码的系统编程语言，无垃圾回收、无运行时，提供所有权与自动 drop，引用无需生命周期标注。工具链含 `om` CLI（run/build/check/fix/doc/test/guide/fix），错误带稳定代码与自动修复标记，`om guide` 以约 4,000 token 输出全语言说明供模型读取。编译后端目前为 Cranelift，LLVM 后端列在路线图；闭包、迭代器与大部分标准库尚未实现。需 Rust stable 与 C 编译器链接，支持 Linux/macOS/Windows，Windows 提供预编译 om.exe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译到原生代码，无 GC 与运行时，泛型单态化
- 引用不需生命周期标注，错误带稳定代码与自动修复（om fix）
- om guide 输出约 4,000 token 的全语言指南，面向 AI agent
- README 内含与 Rust/Python 的速度、token 与 LLM 一次通过率基准

## 适用场景

- 让 LLM agent 首次接触即可编写正确的系统级代码
- 需要无 GC、内存安全的后端服务开发
- 以 region/arena 方式处理请求级内存分配

## 场景标签

 · 领域:编程语言/系统编程

## 证据(README 行号)

> L3:  A systems language aiming for Rust-level speed, faster builds, and no lifetime annotations.
> L55: > **Status: early and experimental.** The compiler produces real native

## 星数曲线

```mermaid
xychart-beta
    title "agnsha/om 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `49708f4e4cb9` · [字段定义](../../DATASET.md)*
