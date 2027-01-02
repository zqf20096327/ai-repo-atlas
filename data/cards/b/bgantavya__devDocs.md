# bgantavya/devDocs

⭐ 14 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/bgantavya/devDocs) · [官网](https://pypi.org/project/devDocs/) · 个人维护

**面向开发者团队的 CLI 工具：扫描项目自动生成 README 文档**

基于 Python 3.8+ 的命令行工具，通过扫描项目目录与源码文件、解析代码/注释/旧 README 提取上下文，调用 Google Gemini API 生成结构化的 Markdown 文档，输出到指定文件夹。提供 include/exclude 文件过滤、保留原 README（需 --overwrite 覆盖）、生成文件夹树等选项。限制：需联网调用 Gemini API，仅输出 .md 格式，API 调用重试逻辑简单，过滤器不支持正则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描项目结构、源码与既有文档，经 Gemini 生成 README
- include/exclude 细粒度文件过滤与默认不覆盖原文件
- 生成可视化文件夹树，输出到独立 --output 目录
- pip 安装，运行时提示粘贴 Gemini API key

## 适用场景

- 给开源项目快速生成一份 README 初稿
- 为内部开发工具补充文档
- 黑客松项目赶时间需要文档

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: `devDocs` is a command-line tool that automatically generates clean, professional `README.md` files by analyzing you
> L26: 3. **Generates** documentation via Google Gemini
> L114: * 📶 Requires internet (for Gemini API)

## 星数曲线

```mermaid
xychart-beta
    title "bgantavya/devDocs 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e83cd4d0ae13` · [字段定义](../../DATASET.md)*
