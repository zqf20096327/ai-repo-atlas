# 19thLabs/19th-runtime

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/19thLabs/19th-runtime) · [官网](https://www.19th.com/docs/runtimes) · 组织维护

**本地 CPU 运行 .tfpb 表格模型的微秒级推理运行时**

用于在应用内本地运行 19th 平台训练产出的 .tfpb 模型文件（约 500 KB–5 MB）的推理运行时：文件为纯数据二进制，预捆绑预处理与 8-bit 量化权重，模型文件不经 Python pickle。提供多语言绑定与预编译包——Python wheel、JavaScript/TypeScript WASM 包、iOS XCFramework、Android AAR、Rust SDK、C ABI（供 C/C++/Zig/Go 调用），CPU 推理无 GPU、无 Python 运行时、无网络调用。预测类型覆盖分类、回归、排序、预测，支持表格、嵌入向量与原始文本输入。可从源码构建（Rust 1.83+、C11 编译器），x86-64 上 Rust 1.89+ 可启用 AVX-512 加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微秒级 CPU 推理，无需 GPU、Python 运行时或网络调用
- 多语言支持：Rust、C/Zig/Go、Python、JS/TS（WASM）、iOS、Android
- 模型文件预捆绑预处理逻辑，跨语言消除训练-服务偏差
- 提供 predict 与逐行特征归因 explain 接口

## 适用场景

- 在移动端离线运行表格数据预测模型
- 在无 GPU 环境的服务中部署分类/回归/排序模型
- 在浏览器或 Node.js 中以 WASM 形式嵌入模型推理
- 用 Rust/C/Go 将预测能力嵌入现有系统

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run 19th models locally in your application. 19th compiles examples of a structured decision into a single `.tfpb` f
> L12: - **Linux, macOS, and Windows** — Python, Rust, or the C API for C, C++, Zig, and Go (shared `glibc` and static `mu

## 星数曲线

```mermaid
xychart-beta
    title "19thLabs/19th-runtime 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `efaa0c7227e9` · [字段定义](../../DATASET.md)*
