# S-L-A-K-E-R/CODEX_C

⭐ 4 · TypeScript · 推送 2026-11-29 · [GitHub](https://github.com/S-L-A-K-E-R/CODEX_C) · [官网](https://s-l-a-k-e-r.github.io/CODEX_C/) · 个人维护

**面向学生与课堂教学的浏览器端 C 语言学习平台**

CODEX C 是为 SLAKER 教学工作流构建的静态 Web 应用：提供 15 节短课、150 道挑战题（核心/可选/黄金扩展）、3 个里程碑项目与全页 CodeMirror 编辑器。学生代码通过 Clang 编译到 WebAssembly 并在 worker 中以 WASI 运行，全部在浏览器内完成，进度保存在本地设备。可本地运行（Node.js）或部署到 GitHub Pages，无需后端、数据库或密钥。当前为课堂预览版，调试器与自动同步等能力未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Clang + WebAssembly 链接器 + WASI 在浏览器内编译运行 C17 代码
- 15 节课与 150 道挑战（45 核心 + 30 可选 + 各自黄金版）
- 支持多源文件、标准输入准备、执行限制与编译器诊断
- 本地进度档案、热力图、备份导出/导入，法英双语界面

## 适用场景

- 课堂上给学生发放章节/挑战直链进行编程练习
- 独立学习 C 语言并按解锁路径推进项目
- 无后端环境下托管一个自包含的 C 练习平台

## 场景标签

 · 领域:教育/编程学习工具

## 证据(README 行号)

> L5: CODEX C combines a guided learning path with short lessons, runnable examples, core challenges, harder gold extensio
> L25: - Real C17 compilation with Clang, a WebAssembly linker, and WASI execution in a worker.
> L29: This is an owner-review preview, not the completed full-year curriculum. Automatic Drive synchronisation, a full C 

## 星数曲线

```mermaid
xychart-beta
    title "S-L-A-K-E-R/CODEX_C 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d71243652c35` · [字段定义](../../DATASET.md)*
