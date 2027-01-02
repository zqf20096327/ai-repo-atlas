# sobhanrajabi31/test-scenario-prompts

⭐ 39 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sobhanrajabi31/test-scenario-prompts) · [官网](https://sobhanrajabi31.github.io/test-scenario-prompts/) · 个人维护

**把代码库转成离线可判定手工 QA 场景书的 AI 技能与提示词包**

以 Agent Skill 形式打包的提示词套件：AI coding agent 读取指定源码后，向预构建的离线 HTML 模板注入 schema:2 的 JSON 数据块，生成带搜索、过滤、进度条与 pass/fail 持久化（localStorage）的手工测试场景手册；Python 校验脚本检查模板完整性、ID 唯一性、章节角色与禁用的模糊措辞。支持英/波斯语、RTL/LTR，零外部依赖；提供 Skills CLI 安装与面向不支持 Skill 工具的独立提示词回退路径。面向 QA/开发者使用。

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

- 预构建 HTML 模板与数据分离，模型只写 JSON 块，v2 免去重写 UI
- validate.py 校验模板完整性、层级 ID、必需章节与模糊措辞禁令
- 期望值必须可判定（具体字符串/HTTP 状态/请求数），禁止编造行为
- 按 localStorage 键 tsp:v2:<project>:<version> 做版本化进度持久化

## 适用场景

- 为项目源码生成带可判定期望值的手工测试场景手册
- 在没有 Skill 支持的聊天工具中粘贴独立提示词做同样的事
- 测试执行时在离线 HTML 中追踪每条用例的 pass/fail 进度

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An Agent Skill — plus standalone fallback prompts — that turns any codebase into an offline, interactive Manual QA
> L5: Install the skill once (or paste a standalone prompt in tools without Skill support). Point your AI coding agent at 
> L80: npx skills add sobhanrajabi31/test-scenario-prompts --skill test-scenario-book

## 星数曲线

```mermaid
xychart-beta
    title "sobhanrajabi31/test-scenario-prompts 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-26", "2027-01-02"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-12-04 38 → 2027-01-02 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `6a4210f9727b` · [字段定义](../../DATASET.md)*
