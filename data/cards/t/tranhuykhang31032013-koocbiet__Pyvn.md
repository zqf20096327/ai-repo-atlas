# tranhuykhang31032013-koocbiet/Pyvn

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tranhuykhang31032013-koocbiet/Pyvn) · [官网](https://github.com/tranhuykhang31032013-koocbiet/Pyvn) · 个人维护

**越南语编程语言：词法/解析/字节码VM + Python桥**

一门以越南语为关键词的编程语言，采用双运行时架构：独立的 Node.js 核心（Unicode Lexer、Parser、字节码编译器、常量折叠优化器、栈式 VM 与独立 LSP，不依赖 CPython），以及面向 Python 3.10+ 的 Bridge（转译器、Linter、Formatter、Web IDE）。附带机器学习框架 pyvn.ml（Tensor、autograd、nn、optim），默认纯 Python 后端，可选 NumPy 加速。当前为 Alpha 版，README 明示不建议用于生产系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 独立 Node.js 核心：字节码 VM 直接执行 .pvc，不经 Python/JS eval
- 越南语关键词与越南–英语双语语法，支持 Unicode NFC/NFD
- pyvn.ml 提供多层神经网络组件与 JSON checkpoint
- 单文件分发 pyvn_single.py / pyvn_single_ml.pyz

## 适用场景

- 用越南语关键词学习编程与编译器原理
- 在 Python 生态中转译运行越南语脚本
- 实验字节码 VM、LSP 与沙箱机制

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L3: **PyVN là một ngôn ngữ lập trình tiếng Việt thực thụ** — sở hữu bộ Lexer Unicode, Parser, Trình biên dịch Bytecode, 
> L41: - **Framework Học máy `pyvn.ml`:** Tensor đa chiều, autograd đảo chiều, `nn` (`Linear`, `Conv1d/2d`, `RNN/LSTM/GRU`


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `20da37d3e3fb` · [字段定义](../../DATASET.md)*
