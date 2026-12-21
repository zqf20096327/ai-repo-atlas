# abukasim0/PromptCore

⭐ 3 · C# · 推送 2026-11-27 · [GitHub](https://github.com/abukasim0/PromptCore) · [官网](https://linktr.ee/abukasim) · 个人维护

**给写 AI 提示词的用户：把一句话想法转成结构化提示词**

Windows 桌面应用（WPF/.NET 10），将一行想法按标准分区（角色、上下文、指令、预期输出等）构建为结构化提示词。提供 8 种任务类型与 9 种模型配置文件，{{variable}} 变量引擎支持自动发现、必填字段与默认值，内置语言与结构优化建议。全部离线运行，提示词保存于本地 SQLite 库，支持搜索、收藏、JSON 导入导出；界面支持阿拉伯语/英语切换与 RTL。提供免安装单文件 EXE，轻量版需 .NET 10 Desktop Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种任务类型与 9 种模型配置文件的提示词模板生成
- {{variable}} 变量引擎：自动发现、必填字段、下拉列表与默认值
- 本地 SQLite 保存库：即时搜索、收藏、JSON 导入导出
- 完全离线运行，阿拉伯语/英语双语界面与 RTL 支持

## 适用场景

- 把一句话想法快速扩写成带标准分区的提示词
- 离线管理个人提示词库并跨设备迁移
- 为不同 AI 模型按对应配置文件组织提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L17: **PromptCore** تطبيق سطح مكتب لويندوز يساعدك على كتابة برومبتات فعّالة للذكاء الاصطناعي:
> L22: كل شيء يعمل **دون اتصال بالإنترنت** — برومبتاتك تُحفظ محلياً في قاعدة SQLite خاصة بك.
> L124: into a well-structured, ready-to-use AI prompt. It ships 8 task types, 9 model

## 星数曲线

```mermaid
xychart-beta
    title "abukasim0/PromptCore 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0d1f4b253090` · [字段定义](../../DATASET.md)*
