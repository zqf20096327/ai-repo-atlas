# xipkit/vibescript

⭐ 17 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xipkit/vibescript) · [官网](https://vibescript-lang.org) · 个人维护

**给应用提供可嵌入的 Ruby 风格沙箱脚本语言，供 AI 编写定制逻辑**

Vibescript 是一个用 Rust 编写、可嵌入宿主应用的静态类型脚本语言，语法受 Ruby 启发。宿主决定脚本可访问的能力与资源上限，类型检查器在执行前发现错误并在诊断中给出修复建议，供人类与 AI 编写定制行为。提供 CLI（运行/检查/格式化/测试）、REPL、语言服务器与 Wasmtime/WASI 构建路径，要求 Rust 1.88 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可嵌入 Rust 应用的沙箱脚本引擎，宿主可控权限与运行限额
- 静态类型检查在执行前给出错误与修复诊断，面向 AI 编写场景
- 附带 CLI、REPL、formatter、test runner 与 language server
- 支持 WASI（wasip1/wasip2）目标，可在 Wasmtime 与 Node 下运行

## 适用场景

- 在宿主应用中允许用户以脚本形式自定义行为
- 让 AI 生成经过类型检查的定制逻辑，宿主保持控制
- 通过 WASM 沙箱运行不受信任的脚本代码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: Vibescript helps power this future with a small, statically typed scripting
> L15: Vibescript’s Ruby-inspired syntax is easy to read. Its type checker catches
> L63: Give an AI author `vibescript::guide()` for the language reference and

## 星数曲线

```mermaid
xychart-beta
    title "xipkit/vibescript 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f5454c983f2c` · [字段定义](../../DATASET.md)*
