# BESSER-PEARL/BESSER

⭐ 223 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/BESSER-PEARL/BESSER) · [官网](https://besser.readthedocs.io/en/latest/) · 组织维护

**低代码平台：画 UML 模型生成全栈应用代码**

BESSER 是基于 Python 的开源模型驱动低代码平台，用户在浏览器编辑器绘制 UML 类图（或用 AI 助手从文字描述生成模型），通过确定性代码生成器产出 FastAPI 后端、React 前端、Django、Spring Boot、Flutter、SQL DDL、Docker Compose、Terraform 等；模板未覆盖的部分由实验性 Spec-Driven Agent 用 LLM 补齐并验证，可用免费层时无需 API key。提供 Web 编辑器免安装路径、Docker 镜像、pip 安装的 Python 库，以及打包给 Claude Code、Cursor 等 AI 编码代理的 Agent Skills。模型作为唯一事实来源，支持修改后重新生成。MIT 许可，由卢森堡 FNR Pearl 资助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 UML/B-UML 模型确定性生成 FastAPI、React、Django、Spring Boot、Flutter、SQL 等代码
- AI 助手可将文字应用描述转为模型；Spec-Driven Agent 用 LLM 补齐模板未覆盖部分并验证
- BESSER Skills 打包给 Claude Code、Cursor、Copilot、Cline 等编码代理使用
- 浏览器免安装路径、Docker 镜像与 pip 安装的 Python 库三种使用方式

## 适用场景

- 画类图直接生成带 CRUD 与校验的 REST API 和数据库
- 用文字描述应用让 AI 建模并生成前后端代码
- 在 AI 编码代理中通过对话完成建模与代码生成

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  BESSER is an open-source, model-driven low-code platform in Python.
> L66: - **Deterministic.** The same model always produces the same code. No prompt roulette for the parts that should be 
> L67: - **AI where templates stop.** The experimental Spec-Driven Agent starts from the generated scaffold, lets an LLM a

## 星数曲线

```mermaid
xychart-beta
    title "BESSER-PEARL/BESSER 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 207 --> 223
    line [208, 209, 210, 211, 213, 215, 216, 217, 218, 220, 221, 222, 222]
```

2026-11-19 208 → 2026-12-18 222（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6744879edfaf` · [字段定义](../../DATASET.md)*
