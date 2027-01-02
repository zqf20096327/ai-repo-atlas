# alexeyw/knotwork

⭐ 75 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/alexeyw/knotwork) · 个人维护

**在安卓手机本地运行的自建 AI 代理应用**

Knotwork 是一个 Android 应用，通过 LiteRT-LM 在手机上运行语言模型，用户的请求经过可自行组装的 pipeline（14 种类型化节点：输入、本地/云端 LLM、工具调用、路由、评估等）处理。默认敏感或破坏性工具调用会暂停等待用户确认；支持 MCP 服务器工具、长期记忆、运行轨迹导出与种子复现校验；数据库经 SQLCipher 加密。需要 Android 14+ 与约 2 GB 可用内存；可通过 Google Play、F-Droid 或 Releases APK 安装，另有 FOSS 构建版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 LiteRT-LM 在设备端运行推理，GPU 加速可选
- 14 种节点类型的 pipeline 编辑器（应用内与离线浏览器编辑器）
- MCP 工具调用与敏感操作默认等待用户确认
- 运行记录含种子与模型文件 SHA-256，可逐字节验证复现

## 适用场景

- 把分享的文章或截图在本地转成结构化笔记存入收件箱
- 用自己的服务器或云端模型 key 组装可控的对话流程
- 用触发器（时间、充电、Wi-Fi）自动启动 pipeline 并以通知回报

## 场景标签

`Agent 记忆` `知识库管理` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L20: Knotwork is an Android app that runs a language model on your phone and lets
> L22: **on-device** through LiteRT-LM (Google's
> L78: - On-device inference through LiteRT-LM: faster with a GPU, slower on CPU

## 星数曲线

```mermaid
xychart-beta
    title "alexeyw/knotwork 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 63 --> 77
    line [64, 65, 66, 68, 69, 72, 73, 74, 75, 76, 75, 75]
```

2026-12-04 64 → 2027-01-02 75（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `edcac5561d9d` · [字段定义](../../DATASET.md)*
