# chapmanjacobd/how

⭐ 4 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/chapmanjacobd/how) · 个人维护

**本地离线终端助手：把自然语言请求转成 shell 命令**

how 是一个 Go 编写的命令行工具，将自然语言描述映射为 shell 命令。它不从 API 获取结果，不使用生成式模型，而是通过 BM25 检索、Model2Vec 静态嵌入匹配和内置配方书，从 tldr-pages、cheat/cheatsheets 及本地 man page 与补全文件构建的参考表中返回经过审核的命令。首次运行下载约 30MB 嵌入模型与快照并建索引；之后查询完全本地、CPU-only、确定性输出。支持按 shell 家族、平台、显示环境过滤配方，并允许用户级与项目级自定义配方文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 + Model2Vec 静态嵌入 + 配方书的检索式匹配，非生成式
- 读取本地 man page 与 bash/zsh/fish 补全文件做选项接地
- 按 shell 家族（bash/fish/powershell/cmd 等）、平台与 X11/Wayland 环境过滤配方
- 支持用户级 recipes.json 与项目级 .how-recipes.json 自定义配方

## 适用场景

- 在无网络或不想暴露遥测的环境里查命令用法
- 用 Ctrl+G 快捷键把命令行上的描述直接替换成对应命令
- 为团队项目提交专属的部署/测试命令配方
- 在多 shell（fish、PowerShell、nushell 等）间获得适配语法的命令

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **how** turns a natural-language request into a shell command. It is a local,
> L4: offline-first alternative to API-backed terminal helpers:
> L83: 1. BM25 over command titles, descriptions, and command text.
> L84: 2. Static embeddings from Model2Vec

## 星数曲线

```mermaid
xychart-beta
    title "chapmanjacobd/how 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-09 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0531ab2c0118` · [字段定义](../../DATASET.md)*
