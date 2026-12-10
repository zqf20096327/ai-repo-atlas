# hideaway007/bigfish-stage

⭐ 6 · JavaScript · 推送 2026-11-13 · [GitHub](https://github.com/hideaway007/bigfish-stage) · 个人维护 · 中文 README

**把 AI 编程 Agent 界面换成波普漫画角色舞台的 DSH 插件与桌面端**

为 DeepSeek Harness 提供红黑波普漫画风格的换肤插件，另有 Electron 桌面外壳、内置 Node.js Web 服务与纯前端离线演示三种运行形态。把代码读写、Diff 审查、权限审批等 Agent 操作以角色立绘演出形式呈现，四位角色绑定不同模型，支持会话中途换角色换模型接力。执行内核依赖本机已装的 dsh/codex CLI，纯前端模式仅回放剧本。仓库未附开源许可证，角色设定遵循 CC BY-NC-SA 4.0 非商业条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 作为 DeepSeek Harness 插件一键安装换肤，复用现有工作区与模型凭证
- 四位角色各自绑定独立模型，支持会话上下文换手接力（Agent Relay）
- 四形态运行：DSH 插件、Electron 桌面、本地 Web 服务、零依赖静态演示
- 权限审批、上下文压缩、Git Diff 查看与单文件撤回等工程交互

## 适用场景

- 为现有 DeepSeek Harness 安装皮肤化角色演出界面
- 在半屏分屏下边用 IDE 边查看 Agent 的可视化操作演出
- 通过角色切换让不同模型接手同一编程会话的不同环节
- 零配置浏览器演示模式体验交互原型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **BigFish Stage · 大肥鱼工作台** 将两者合二为一：以工业级的 **DeepSeek Harness (DSH)**（及本地多适配器服务）作为真实执行内核，采用原创的 **高反差红黑斜切波普漫画分镜 HUD（Po
> L58: ## 一仓多态：4 种运行与交付方式
> L60: 同一个仓库同时支持 **DSH 插件、Electron 桌面外壳、内置本地 Web 服务、纯静态剧本演示** 四种模式。不同模式的底层内核与能力边界如下：

## 星数曲线

```mermaid
xychart-beta
    title "hideaway007/bigfish-stage 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-02 3 → 2026-12-10 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `69a2d6074d29` · [字段定义](../../DATASET.md)*
