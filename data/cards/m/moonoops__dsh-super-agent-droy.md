# moonoops/dsh-super-agent-droy

⭐ 36 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/moonoops/dsh-super-agent-droy) · 个人维护 · 中文 README

**DeepSeek Harness 的个人本地 SuperAgent 插件：主控+多 Worker 调度**

基于 DeepSeek 官方 dsh-superagent-prototype 改造的 DSH 插件，将主对话窗口升级为个人主控中枢（Droy）：日常问答在当前会话即时响应，复杂任务派发至后台独立工作区（Droy's table）由 architect/engineer/writer 等角色 Worker 并行执行，主会话不阻塞并支持步间引导与急停。含 Core4 四文件身份核心（写前 SHA-256 备份）、三级权限隔离，以及可插拔的 Hindsight 双层记忆库（私有库/共享库，默认关闭）。以 Node.js 源码构建后链接至 DSH profile 运行。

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

- 单窗口准全双工：主控派发后台 Worker 后会话不阻塞，支持 Next-Step Auto-Steer 步间引导与即时急停
- Core4 四文件身份核心，写入前确认审阅、SHA-256 版本化备份，不注入 Worker 提示词
- Hindsight 双层记忆库：私有库仅主控读写、共享库 Worker 可读写，Worker 被工具层硬拦截访问私有库
- 多角色可定制 Worker 池，每角色独立绑定 Provider/Model/推理强度，3 普通+1 紧急槽调度

## 适用场景

- 在本地桌面端维护一个常驻个人主控助手，长期沉淀偏好与上下文
- 同一对话框内边聊天边让后台 Worker 并行做架构设计、编码或写文档
- 隔离个人隐私记忆与工程工单经验，跨会话继承上下文

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: 面向 DeepSeek Harness（DSH）的个人化本地 SuperAgent 插件——在单窗口实现准全双工对话与多角色后台调度，用双层 Hindsight 记忆库与 Core4 身份核心守护长期上下文。
> L20: SuperAgentDroy 基于 DeepSeek 官方开源的 `dsh-superagent-prototype` 深度改造而来。官方原型重点面向团队值守场景（接入 GitHub Webhook、飞书机器人、Source Ev
> L137: - 已安装 **DeepSeek Harness（DSH）** 桌面客户端

## 星数曲线

```mermaid
xychart-beta
    title "moonoops/dsh-super-agent-droy 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-09 36 → 2026-12-10 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `713bccf6cfbd` · [字段定义](../../DATASET.md)*
