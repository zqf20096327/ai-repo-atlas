# alisaitteke/photoshop-mcp

⭐ 1,284 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alisaitteke/photoshop-mcp) · [官网](https://photoshop-mcp.com) · 个人维护

**通过 MCP 让 Claude/Cursor 用自然语言控制 Photoshop**

面向 Photoshop 的 MCP 服务器：将 144 个工具（127 个原子操作 + 17 个一步式配方）暴露给 MCP 客户端，用户以自然语言描述编辑意图，由 AI 读取文档状态、规划步骤并在 Photoshop 中执行，每个配方合为单个可撤销步骤，出错时 AI 读取结构化错误重试。支持内置聊天窗口或接入 Cursor、Claude、VS Code 等客户端；实验性的 Jev 路由可对 26 个安全命令免 LLM 直接执行。要求 Photoshop 2012+ 与 Node.js 18+，支持 Windows/macOS，非 Adobe 官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 144 个 Photoshop 工具（127 原子 + 17 配方）通过 MCP 协议暴露
- Jev 路由：26 个安全命令免 LLM 调用直接执行（实验性、需 opt-in）
- 批量处理文件夹、抠图保留/排除内容、一步撤销的配方机制
- 多语言 README 与内置浏览器聊天窗口

## 适用场景

- 用自然语言让 AI 批量抠图、加水印、导出社交平台尺寸
- 把宽图拆成 Instagram 轮播图
- 给设计师/运营做照片修正与人像修图
- 在千层大文件中快速列出与重命名图层

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L23: **Chat with Photoshop like a colleague.** Describe what you want in plain words —
> L35:  Jev routes each prompt before any LLM runs: one safe command goes straight to Photoshop with no LLM call; plans, v
> L152: claude mcp add photoshop -- npx -y @alisaitteke/photoshop-mcp

## 星数曲线

```mermaid
xychart-beta
    title "alisaitteke/photoshop-mcp 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 973 --> 1312
    line [1001, 1012, 1017, 1024, 1029, 1035, 1048, 1065, 1071, 1077, 1081, 1090, 1110, 1116, 1136, 1144, 1165, 1178, 1182, 1190, 1203, 1217, 1229, 1236, 1247, 1272, 1284]
```

2026-12-02 1,001 → 2026-12-31 1,284（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dc8326fa68c4` · [字段定义](../../DATASET.md)*
