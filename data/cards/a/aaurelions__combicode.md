# aaurelions/combicode

⭐ 35 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aaurelions/combicode) · 个人维护

**把整个项目代码打包成单文件的 CLI 工具，供 LLM 使用**

用 Rust 编写的命令行工具，将项目目录打包为一个文本文件，包含提示、带类/函数及精确行号的代码地图和完整代码三部分。遵循 .gitignore 与自定义忽略规则，支持 include/exclude/omit-content 过滤、内置与自定义提示，输出文件可经 restore 命令逐字节还原为原文件，还原时拒绝不安全路径。提供 npm、PyPI、Homebrew、Cargo 及 GitHub 预编译二进制安装，无需用户安装 Rust/Node/Python 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码地图含目录树与每文件的类/函数轮廓，行号精确可定位
- 打包文件可用 combicode restore 逐字节还原为原文件
- 遵循 .gitignore/.ignore/.combicodeignore 并自动跳过 node_modules 等非源文件
- 单二进制发行，支持 Linux/macOS/Windows 的 x64 与 ARM64

## 适用场景

- 把代码库打包喂给 LLM 作为上下文
- 用 --only-map 生成的代码轮廓浏览项目结构
- 用单文件形式在工具间传输整个项目代码

## 场景标签

 · 领域:开发者工具/LLM 辅助

## 证据(README 行号)

> L8: **Give an LLM your whole project in one file, with a map it can navigate by.**
> L12: Combicode packs a project into one text file. The file contains:
> L33: Combicode is a single native binary written in Rust. The npm and PyPI packages contain the same binary, so you do n

## 星数曲线

```mermaid
xychart-beta
    title "aaurelions/combicode 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-24 35 → 2026-12-23 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3b55befc4549` · [字段定义](../../DATASET.md)*
