# huizhi-ai/AI-Auto-Testcase

⭐ 5 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/huizhi-ai/AI-Auto-Testcase) · 组织维护 · 中文 README

**让 AI 按个人习惯从需求生成功能测试用例的规则套件**

将一位测试工程师的用例编写方法沉淀为规则文件与辅助脚本的套件：规则规定用例三段结构（主体/补充场景/大概率不要）、前置条件嵌套写法与 21 个发散角度；AI（Cursor、ChatGPT 等可读文件的助手）读取规则与项目口径文件后生成 Markdown 用例；Python 脚本提供 lint 自查、转 XMind、转 xlsx 及初稿与定稿差异对比，差异可回写规则形成迭代。需 Python 3.8+，转 xlsx 需 openpyxl。README 明确指出 AI 产出必须人工审查，规则需按个人习惯修改。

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

- 规则文件驱动 AI 生成：用例习惯、生成流程、项目口径分离管理
- lint_cases.py 自查脚本与 21 个发散角度清单
- diff_cases.py 对比 AI 初稿与人工定稿，计算主体保留率并回写规则
- 生成结果转 XMind 与 xlsx（含 --split 分需求导出）

## 适用场景

- 让 AI 按自己的用例书写习惯生成功能测试用例
- 测试团队沉淀个人用例方法论为可复用规则
- 将 Markdown 用例转成 XMind 或 Excel 导入测试平台

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一套让 AI（Cursor、Claude、ChatGPT 等任何能读文件的 AI）**按你的习惯**从需求生成功能测试用例的规则 + 小脚本。
> L5: 它不是一个「一键出用例」的黑盒，而是把一个测试同学的写用例方法沉淀成文件：规则写下来、AI 照着写、脚本帮你自查和转格式、你改完的稿再反过来更新规则。
> L75: AI 会：读规则 → 先问重要疑问 → 先搭骨架 → 写 Markdown → 跑 `lint_cases.py` 自查到通过 → 转 XMind。

## 星数曲线

```mermaid
xychart-beta
    title "huizhi-ai/AI-Auto-Testcase 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-17 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `dfd831659496` · [字段定义](../../DATASET.md)*
