# getway/tingyin-canvas

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/getway/tingyin-canvas) · [官网](https://demo.oneops.top/) · 个人维护 · 中文 README

**面向 AI 视频创作的开源无限画布分镜工作台**

以卡片+连线的无限画布组织 AI 视频生产：每个镜头/参考图/提示词各占一张卡，连线声明参考关系，改一镜只重新生成一镜并保留版本对比。内置 5 个视频模板与 6 个图片模板，可导入 ComfyUI 工作流、挂任意 OpenAI 兼容接口；本身不含模型权重、不做本机推理，生成任务交给 ComfyUI 或云端 API。提供终端运行、Windows 桌面安装包与 MCP/Agent 三种跑法，数据本地 JSON 存储，另有 34 个 MCP 工具供本地 AI 操控画布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 卡片+连线表达镜头与参考图关系，改一镜只重新生成一镜
- 内置 5 视频 + 6 图片模板，支持导入 ComfyUI 工作流
- 任意 OpenAI 兼容接口均可接入（设置→模型接入）
- 34 个 MCP 工具，可由 Claude Desktop/Cursor 等操控画布

## 适用场景

- 分镜制作用画布管理每个镜头的参考图、提示词与版本
- 已有 ComfyUI 工作流，想在画布上可视化组织生成流程
- 接自有云端 API 做图/视频生成并逐镜头迭代
- 用本地 Agent（MCP）批量操作画布文件与节点

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **听音 Canvas 是一款面向 AI 视频创作的开源无限画布工作台。**
> L111: `fastapi` `uvicorn` `python-multipart` `pillow` `httpx` `mcp` —— 不需要 torch、numpy，也没有要编译的东西。生成任务交给 ComfyUI 或云端 API，
> L192: - **不带模型权重**，不内置推理引擎；生成能力取决于你接的 ComfyUI 或云端账号。

## 星数曲线

```mermaid
xychart-beta
    title "getway/tingyin-canvas 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 13
    line [4, 5, 6, 7, 8, 9, 11, 12, 12]
```

2026-12-02 4 → 2026-12-26 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c7343f16f111` · [字段定义](../../DATASET.md)*
