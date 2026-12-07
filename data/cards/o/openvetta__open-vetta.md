# openvetta/open-vetta

⭐ 618 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/openvetta/open-vetta) · [官网](https://www.openvetta.com) · 组织维护 · 中文 README

**本地优先的桌面 AI agent 工作区：代码/文档/数据任务一站执行**

开源桌面应用（Apache-2.0，Electron，覆盖 macOS/Windows/Linux），把模型、项目文件、本地工具和可复用能力整合到一个工作区。支持 BYOK 接入各提供商、OpenAI 兼容端点或本地推理；agent 可检查工作区、在权限边界内调用工具、生成真实文件并保留可审查的执行轨迹。功能含 Git 面板与 AI 提交信息、SSH 远程开发、设计画布 Vetta Design、定时自动化与跨目录批处理任务，通过 skills、MCP、插件、SDK/CLI 扩展。运行源码需 Bun 1.3+ 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入提供商、OpenAI 兼容端点或本地推理
- 工具调用带权限确认，执行轨迹可审查、可逐文件回退
- SSH 远程开发与端口映射，密钥与会话历史留在本机
- 自动化调度与跨目录批处理任务（按产物文件判定完成）

## 适用场景

- 在一个桌面工作区里完成编码、文档、数据处理任务
- 在本地克隆中让 AI 起草 issue 回复或审查 PR，确认后才发布
- 把成熟工作流定时运行或批量套用到数百个文件夹
- 用描述生成多设备可交互的 React 界面设计稿

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L24: Open Vetta brings models, project files, local tools, and reusable capabilities into one desktop workspace. Use it 
> L35: |**Bring your own models**|Connect supported providers, OpenAI-compatible endpoints, or local inference through BYO
> L38: |**Reusable workflows**|Extend the agent with skills, MCP servers, plugins, themes, knowledge, batch tasks, and aut

## 星数曲线

```mermaid
xychart-beta
    title "openvetta/open-vetta 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 266 --> 650
    line [298, 302, 301, 300, 299, 300, 299, 302, 463, 492, 508, 515, 517, 523, 544, 564, 567, 599, 618]
```

2026-11-07 298 → 2026-12-07 618（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `65fb4cd0d2c8` · [字段定义](../../DATASET.md)*
