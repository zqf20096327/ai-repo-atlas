# jeanCarloMachado/PythonSearch

⭐ 14 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/jeanCarloMachado/PythonSearch) · 个人维护

**个人启动器：以 Python 代码存储并秒级检索链接、命令、代码片段与文件**

一个面向个人生产力工具链的启动器与搜索引擎：把链接、命令、脚本、提示词、代码片段和文件作为 Python 字典条目存储，借助 git 保存历史，可像普通代码一样重构和复用。检索由 Rust 编写的原生窗口完成，结合模糊匹配、BM25 与使用频率/新近度排序，1 万条目检索在毫秒级；条目可绑定全局快捷键。条目运行逻辑留在 Python 侧，通过 pip 安装包并需克隆仓库、以 Rust 1.82+ 工具链构建 UI 二进制，支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 条目以 Python 字典+git 历史形式存储，可重构、复用与生成
- 模糊匹配+BM25+使用频率/新近度组合排序，检索毫秒级
- Rust 原生窗口（ps_ui 启动器、register_new_rust 注册表单）
- 任意条目可定义全局快捷键，兼容 Karabiner/GNOME/XFCE

## 适用场景

- 用几个按键快速查找并运行链接、命令和代码片段
- 把剪贴板内容一键登记为可复用的启动条目
- 将日常生产力动作沉淀为带 git 历史的代码库

## 场景标签

 · 领域:生产力工具/桌面启动器

## 证据(README 行号)

> L3: **A search engine for your links, commands, snippets and files, stored as Python code.**
> L31: The windows are native and written in Rust, so they open fast. Your entries and everything they run
> L36: Shown at the top of this page. `ps_ui` keeps all entries in memory and ranks them as you type,

## 星数曲线

```mermaid
xychart-beta
    title "jeanCarloMachado/PythonSearch 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b54491f02e2a` · [字段定义](../../DATASET.md)*
