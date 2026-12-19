# Invarisum/Novium-Universal-Package-Manager

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Invarisum/Novium-Universal-Package-Manager) · [官网](https://x.com/Invarisum) · 个人维护

**把全新 Windows/Linux 电脑配置为可编码、本地 AI 开发环境的包管理器**

NUPM 是一个跨 Windows 与 Linux 的通用包管理器：`nupm setup` 探测 Python、git、curl、CMake、Node、Go、uv、Cargo 等工具缺口并经用户批准安装；`nupm dev-tools` 安装 llama.cpp 与 Rust 工具链。日常命令覆盖依赖同步、构建、运行、测试与升级，manifest 声明 lang/cabi/model/dataset 等 8 个域，lockfile 提供确定性解析，全局内容寻址缓存在项目间共享。下载经 SHA-256 校验，无遥测。当前 v1.4-b2 为 beta，API 与格式可能变动；macOS 尚未支持。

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

- 一条命令探测并补齐 Python/git/CMake/Node/Go 等开发工具链（--dry-run 预览）
- manifest 8 个域声明项目，lockfile 内容哈希、字节级可复现
- 全局内容寻址缓存 ~/.novium/pkg 跨项目共享包、运行时、模型
- 供应链安全：SHA-256 校验、可选 Ed25519 签名索引、SBOM 导出

## 适用场景

- 新装 Windows/Linux 机器上一键配齐开发环境
- 安装 llama.cpp 与 Rust 工具链做本地 AI 开发
- 多个项目共享一份包缓存以减少重复下载
- 通过 lockfile 保证团队依赖解析可复现

## 场景标签

 · 领域:开发者工具/包管理

## 证据(README 行号)

> L12: **Turn a fresh Windows or Linux PC into a ready-to-code, local-AI development
> L25: nupm dev-tools --yes    # llama.cpp + Rust toolchain, parallel downloads with progress + ETA
> L32: `nupm dev-tools` adds the latest llama.cpp plus Rust (cargo, clippy, rust-std,

## 星数曲线

```mermaid
xychart-beta
    title "Invarisum/Novium-Universal-Package-Manager 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d80b464884ba` · [字段定义](../../DATASET.md)*
