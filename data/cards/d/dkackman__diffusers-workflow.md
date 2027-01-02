# dkackman/diffusers-workflow

⭐ 23 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dkackman/diffusers-workflow) · 个人维护

**让 AI agent 驱动本地 GPU 跑 Diffusers 的 MCP 工作流服务**

将 Hugging Face Diffusers 封装为 MCP server、工作流运行时与 Web 应用三部分：以 JSON 格式的命名步骤工作流串联图像、带声视频、音乐、语音与剪辑步骤，agent（Claude Code 或任意 MCP 客户端）选择/编写工作流、校验参数、按本机运行历史估算 GPU 分钟数后执行，结果在浏览器 UI 中查看、改参重跑。支持 CUDA、Apple Silicon MPS 与 CPU，安装器自带 Python；多数模型为 gated，需在 Hugging Face 申请访问并 hf auth login。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作流为 JSON 步骤文档，运行前做 schema 与管线签名校验并报价 GPU 分钟数
- 覆盖文生图、视频、音乐/语音、修复增强、跨片段剪辑与 OpenTimelineIO 导出
- 内置 ComfyUI 对照说明：工作流由 agent 编写而非手工连线
- 支持 GPU 主机以 --mcp + token 经 HTTP 远程连接

## 适用场景

- 让 Claude Code 帮我生成并剪辑一支音乐视频
- 在本机 GPU 上批量跑文生图并对比多次出图
- 给 footage 做放大、上色、补帧等修复处理
- 把多段生成镜头拼成时间线导入 DaVinci Resolve

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L11: diffusers-workflow turns Hugging Face Diffusers
> L13: in between, each a step that can feed the next. **An agent does the work.** Claude Code,
> L14: or any MCP client, picks or writes the workflow, checks what it

## 星数曲线

```mermaid
xychart-beta
    title "dkackman/diffusers-workflow 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 18 --> 24
    line [19, 22, 23, 23]
```

2026-12-03 19 → 2027-01-02 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c9dc420a7e3e` · [字段定义](../../DATASET.md)*
