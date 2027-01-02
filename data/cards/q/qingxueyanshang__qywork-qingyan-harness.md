# qingxueyanshang/qywork-qingyan-harness

⭐ 39 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/qingxueyanshang/qywork-qingyan-harness) · [官网](https://qywork.io) · 组织维护 · 中文 README

**面向终端用户的多模型多 Agent 协作桌面 Agent 工作台**

以 Agent = Model + Harness 为结构的桌面工作台：模型负责推理，本产品提供工具执行、上下文管理、记忆、Skills、MCP 与任务编排，并集成为本地工作台。支持接入 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 三类接口及兼容服务与本地模型服务，多 Agent 组成 DAG 分工并带检查点审查；可直接用于编程、制作 PPT 与 Office 文档、在画布生成图像与视频。桌面安装包约 41 MiB，采用 QyWork 社区许可（非标准开源许可），部分商业场景须书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型接入：三类接口协议，多服务多模型会话内切换，主/子 Agent 可用不同模型
- 多 Agent Graph 协作：DAG 依赖、并行分工、异步执行与检查点审查
- 模块化 Harness：Skills、Memory、MCP、Plugins、Agent Team 均有管理入口
- 工作台覆盖文件编辑、浏览器与终端、Office 文档读写、画布图像/视频生成

## 适用场景

- 用一个工作台接入多家模型服务做编程与代码修改
- 通过 Agent 编排批量生成角色图、场景图与分镜视频
- 让 Agent 读取并制作可编辑的 Word、PPT、Excel 文档
- 组合领域技能、项目记忆与业务系统 MCP 运行领域任务

## 场景标签

`多智能体` `视频生成` `图像生成` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **支持多模型接入与多 Agent 协作的轻量化 Agent Harness，源码公开。**
> L5: Agent = Model + Harness。模型负责推理，QyWork 提供工具执行、上下文管理、记忆、技能与任务编排，
> L100: |画布|在画布中编排图像、视频与音频生成卡及其连线，运行生成、截取视频帧、导出时间线成片；Agent 可新建、读取、修改与运行画布，也可以在会话中直接生成图像、视频与音频。生成模型可配置在自行添加的模型服务下，登录 QyWork

## 星数曲线

```mermaid
xychart-beta
    title "qingxueyanshang/qywork-qingyan-harness 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 28 --> 41
    line [29, 30, 31, 34, 37, 38, 40, 39, 39]
```

2026-12-04 29 → 2027-01-02 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7386c53616e0` · [字段定义](../../DATASET.md)*
