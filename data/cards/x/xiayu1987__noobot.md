# xiayu1987/noobot

⭐ 198 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/xiayu1987/noobot) · 个人维护 · 中文 README

**自托管 AI agent 工作区：工具调用、多模型路由、3D角色动画**

基于 Node.js、Vue 3 与 Electron 构建的开源 Web 与桌面 AI agent 应用，从单一自托管部署提供隔离的用户工作区、持久会话、可扩展工具（文件操作、脚本执行、浏览器自动化、LibreOffice、FFmpeg）、多模型族路由、MCP 连接器与多 agent 编排。特色功能为通过自然语言生成 3D 角色动画并以 Three.js 渲染，无需动画代码。安装方式包括 Windows 安装包、macOS 包（未签名，需绕过 Gatekeeper）与 Linux/macOS 的 ./start.sh 脚本部署；执行隔离可选 Docker 沙箱（默认）或主机直跑。要求 Node.js 24/26、npm 12，仅支持 Linux/macOS 服务端部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多用户工作区与会话隔离，含持久附件与执行历史
- 多模型族路由、工具调用、流式与多模态能力配置
- MCP 服务器与数据库/终端/邮件/自定义服务连接器
- 自然语言创建 3D 角色动画，无需动画代码

## 适用场景

- 自托管团队共享的多用户 agent 工作区
- 多模型路由与工具调用的统一接入
- 用对话方式生成和迭代 3D 角色动画
- 多 agent 任务委派与语义工作流编排

## 场景标签

`模型网关` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Cheap Money-Saving Self-hosted AI agent workspace for tool calling, multi-model routing, MCP, and multi-agent work
> L18: Noobot is an open-source Web and desktop AI agent application built with Node.js, Vue 3, and Electron. It provides 
> L99: - The wizard lets you pick the model from the built-in model library. `api_key` and `base_url` are optional; when l

## 星数曲线

```mermaid
xychart-beta
    title "xiayu1987/noobot 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-26", "2026-11-28", "2026-12-05"]
    y-axis "stars" 189 --> 199
    line [192, 190, 191, 194, 195, 196, 198, 198]
```

2026-11-02 192 → 2026-12-05 198（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3c53529d0d2a` · [字段定义](../../DATASET.md)*
