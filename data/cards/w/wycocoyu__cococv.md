# wycocoyu/cococv

⭐ 192 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wycocoyu/cococv) · [官网](https://cococv.cn) · 个人维护 · 中文 README

**AI 简历平台：对话生成、诊断并直出 XeLaTeX 一页纸 PDF**

面向求职者与开发者的 AI 简历工作站：通过自研 Pi-Core 流式 Agent 串联读档解析、可解释诊断与 JD/ATS 对齐、建议卡片与局部改写，每次修改同步驱动右侧实时预览。支持 PDF/图片/截图解析导入，缺失数据标为【待补】而非编造。交付以服务端 XeLaTeX+CTeX 编译一页纸 PDF 为主、27 套 HTML 模板为辅，内置 30 枚公司 Logo 与 33 枚高校校徽。支持 BYOK、隐私脱敏，另提供零依赖 Agent Skill 与 cococv/resume-agent CLI，可接入 Codex、Claude Code、Cursor 等本地编码助手。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pi-Core Agent 四工具链：cv_reader→cv_analyzer→cv_suggestions→cv_editor，支持单条一键改写
- XeLaTeX + HTML 双渲染引擎，内置中文 /ToUnicode CMap，文字可复制检索
- 零依赖 Agent Skill（仅需 Python 3.10+），适配 Codex/Claude Code/Cursor 等宿主
- 隐私模式下大模型调用前自动匿名化个人信息、返回后本地还原

## 适用场景

- 从旧简历 PDF/截图或零素材问答引导生成求职简历
- 按目标 JD 做 ATS 对齐诊断并逐条改写
- 在 Codex/Claude Code 等本地助手里用 Skill 离线整理简历并云端编译 PDF
- 本地 Docker 部署私有简历服务并保留纯离线 HTML 导出

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: ### AI 简历工作室 · 对话成稿、可解释诊断与 XeLaTeX 一页纸高清直出
> L83: - **专职工具链闭环**：串联 **读档解析（`cv_reader`）→ 可解释诊断与 JD / ATS 对齐（`cv_analyzer`）→ 结构化建议卡片（`cv_suggestions`）→ 精准局部改写（`cv_edit
> L111: cp .env.example .env   # 填入 DEEPSEEK_API_KEY / ZHIPU_API_KEY / JWT_SECRET_KEY

## 星数曲线

```mermaid
xychart-beta
    title "wycocoyu/cococv 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 180 --> 193
    line [181, 182, 183, 185, 186, 187, 188, 189, 190, 191, 192, 192]
```

2026-11-17 181 → 2026-12-16 192（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `761019d53c6c` · [字段定义](../../DATASET.md)*
