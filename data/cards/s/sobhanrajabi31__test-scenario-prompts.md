# sobhanrajabi31/test-scenario-prompts

⭐ 39 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sobhanrajabi31/test-scenario-prompts) · [官网](https://sobhanrajabi31.github.io/test-scenario-prompts/) · 个人维护

**让 AI agent 从代码库生成可判定手动测试场景书的提示词套件**

一套提示词+预构建 HTML 模板+Python 校验器的套件：用户将 AI 编码 agent 指向源码（或 demo 模式），模型只写入 schema:2 的 JSON 数据块，模板负责渲染、XSS 转义、RTL/LTR、主题、搜索过滤与 localStorage 进度持久化；validate.py 校验模板完整性、层级 ID、禁用模糊措辞与交叉引用。产物为单文件离线 HTML/Markdown，支持中/波斯语输出。要求 Python 3.8+（仅标准库），零 pip 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个期望必须可判定：精确字符串/数字/HTTP 状态/CSS 类/存储键，模糊措辞被禁用
- 路由、消息与常量须来自真实代码，歧义以 decision 行呈现而非编造
- 进度按项目/版本存入 localStorage，file:// 打开互不覆盖
- Agent Skill 打包，可放入 Antigravity/Claude Code 技能目录按描述调用

## 适用场景

- 为 Web/API/移动/桌面/CLI 项目生成手动 QA 场景书
- 替换易腐烂的模糊测试文档，产出可逐项判定的用例
- 离线追踪测试执行进度并导出 CSV/JSON 结果

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Point your AI coding agent at your source files (or use `demo` mode). It writes a validated JSON data block into a p
> L35: - A **Python validator** verifies template integrity, unique hierarchical IDs, required section roles, banned vague
> L75: Copy `skills/test-scenario-book/` into your agent's skills directory:

## 星数曲线

```mermaid
xychart-beta
    title "sobhanrajabi31/test-scenario-prompts 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2027-01-01"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-12-03 38 → 2027-01-01 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `dea6dc318735` · [字段定义](../../DATASET.md)*
