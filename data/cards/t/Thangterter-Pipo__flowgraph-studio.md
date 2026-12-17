# Thangterter-Pipo/flowgraph-studio

⭐ 8 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Thangterter-Pipo/flowgraph-studio) · 个人维护

**把 Google Flow 变成节点式 AI 视频工作流工作室的 Chrome 扩展**

Chrome MV3 扩展，100% 客户端运行、无后端。用户在类型化节点画布上编排 Google Flow (Veo) 视频生成流程：文本或 .docx 剧本经 AI Director 规划为多场景 DAG（Prompt→Gemini Enhance→T2I→4K Upscale→Storyboard 3×3→I2V→本地拼接）。内置 WebCodecs 60FPS 拼接、WebGPU 去水印、16 模板、18 技能；附带 MCP Server 供 Claude/Cursor 等外部 agent 控制画布。依赖已登录的 Google Flow 账户与 Chrome 120+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个运行时执行器 + 16 个生产模板的类型化 DAG 画布
- AI Director：自然语言/.docx 剧本→完整多场景工作流，含矛盾提示拦截
- WebCodecs 60FPS 本地拼接与 FP16 WebGPU FDnCNN 去水印（0 积分）
- 开放 MCP Server：47 工具，支持 stdio 与 Streamable HTTP + Bearer 认证

## 适用场景

- 在浏览器中用节点图批量编排 Veo 多镜头短片
- 上传 Word 剧本自动生成分镜工作流并锁定角色一致性
- 让 Claude/Cursor 等 MCP 客户端远程操控画布并请求渲染
- 在本地对生成的片段做拼接与水印清理而不消耗积分

## 场景标签

`工作流自动化` `视频生成` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Turn Google Flow into an open-source, node-based AI filmmaking studio — with an AI Director, MCP Server, 60 FPS off
> L36: > Compile ideas or `.docx` screenplays into reproducible multi-scene DAGs (`Prompt → Gemini Enhance → T2I → 4K Upsc
> L186: FlowGraph Studio runs **100% client-side inside Chrome Manifest V3** with a **Zero-Backend, Zero-DBMS 3-Tier Brows

## 星数曲线

```mermaid
xychart-beta
    title "Thangterter-Pipo/flowgraph-studio 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-14 6 → 2026-12-17 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `b35faf1b5273` · [字段定义](../../DATASET.md)*
