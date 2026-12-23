# anthropics/cargo-nix-plugin

⭐ 86 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/cargo-nix-plugin) · 组织维护

**Nix 插件：原生解析 Cargo workspace 并按 crate 构建**

以 Nix 插件（primop `builtins.resolveCargoWorkspace`）实现的原生 Cargo workspace 解析器，替代 crate2nix 生成的数万行 `Cargo.nix` 文件。求值时直接读取 `Cargo.lock` 与 sparse registry index，无需 cargo 二进制，也可传入预生成的 `cargo metadata` JSON；输出接入 `buildRustCrate` 的 attrset，按 crate 级构建。附带缓存 clippy 检查、`runTests`/`doctest` 测试封装与 `cargo-nix-prefetch` 离线预取工具。限制：插件必须由编译时对应的 Nix 版本加载，`Cargo.toml`/`Cargo.lock` 不能是逃出源码树的符号链接。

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

- 以单个 primop 在求值期直接解析 `Cargo.lock` 与 sparse registry index，无需 cargo 二进制
- 按 crate 级构建，自动接线依赖，支持 proc-macro 交叉编译与 crate overrides
- 依赖用 rustc 编译一次并缓存于 Nix store，clippy 仅复查 workspace 成员
- 提供 cargo-nix-prefetch 离线预取与镜像配置（.cargo/config.toml / netrc 凭据）

## 适用场景

- 在 Nix 构建中无需检入生成的 Cargo.nix 即可构建 Rust workspace
- 无 cargo 二进制的求值环境（如受限 CI）解析依赖图
- 对大型 workspace 做缓存加速的 clippy 检查并发布 JSON 诊断报告
- 在 Nix 沙箱内运行单元/集成测试与 doctest

## 场景标签

 · 领域:开发工具链/构建系统

## 证据(README 行号)

> L1: # cargo-nix-plugin
> L3: A Nix plugin that resolves Cargo workspaces natively, replacing the generated
> L318: 1. **Nix plugin**: Adds a `builtins.resolveCargoWorkspace` primop to Nix. When

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/cargo-nix-plugin 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 79 --> 87
    line [80, 82, 83, 84, 85, 86, 86]
```

2026-11-24 80 → 2026-12-23 86（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `2e63e2ae3157` · [字段定义](../../DATASET.md)*
