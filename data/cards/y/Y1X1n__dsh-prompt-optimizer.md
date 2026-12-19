# Y1X1n/dsh-prompt-optimizer

⭐ 41 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Y1X1n/dsh-prompt-optimizer) · 个人维护 · 中文 README

**DeepSeek Harness 插件：发送栏一键优化提示词草稿**

面向 DeepSeek Harness（DSH）用户的插件，在会话发送栏旁提供「优化」按钮，对当前输入的提示词草稿做五维诊断（目标/上下文/约束/结构/输出规格）并生成改写稿，结果经 SSE 流式逐段上屏，支持替换输入框（可撤回）、复制与重新优化。默认复用当前会话的模型路由，具备双策略优化（模板规范化 / 有上下文润色）、保真自检、轻量记忆链、回退模型 failover 与超时看门狗等机制。以 npm 包/Release tarball/源码形式安装，需 DSH 0.1.0-rc.7+ 宿主环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五维诊断 + 改写稿 SSE 流式上屏，可替换/复制/撤回
- 模型路由默认跟随当前会话，支持回退模型 failover 与连通性探活
- 双策略优化：无上下文按结构模板改写，有上下文提炼意图后润色
- 轻量记忆链：在上一轮优化稿基础上延续修改

## 适用场景

- 在 DSH 会话里发送前快速优化提示词草稿
- 携带会话上下文让优化贴合当前对话意图
- 长草稿场景下自适应输出上限并流式预览结果

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: DeepSeek Harness 插件:在会话输入框(发送栏)旁提供一个「优化」按钮(✨ 图标),一键分析并优化当前输入的提示词草稿,**结果经 SSE 流式逐段上屏**。优化调用默认复用当前会话的模型路由(每次点击实时读取,会话
> L14: - **Host 半侧**:注册 `POST /dsh-prompt-optimizer/optimize`(SSE 流式)与 `POST /dsh-prompt-optimizer/test-model`(连通性探活)两条路由,

## 星数曲线

```mermaid
xychart-beta
    title "Y1X1n/dsh-prompt-optimizer 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 33 --> 42
    line [34, 35, 36, 41, 41]
```

2026-11-20 34 → 2026-12-19 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b4cd7245f976` · [字段定义](../../DATASET.md)*
