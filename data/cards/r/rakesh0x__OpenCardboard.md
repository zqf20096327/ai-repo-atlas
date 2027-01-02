# rakesh0x/OpenCardboard

⭐ 111 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rakesh0x/OpenCardboard) · [官网](https://rakeshisanengineer.tech/opencardboard) · 个人维护

**本地优先的对话剪辑 AI 视频编辑器**

Electron + React + ffmpeg 桌面应用：导入原始素材后经本地转录（whisper.cpp）、场景与节拍检测，用户通过聊天描述即可驱动 30+ 类型化工具完成剪辑、卡拉OK字幕、节拍同步与动效合成，时间线以 append-only op 日志为唯一事实来源，支持精确撤销与崩溃恢复。内置本地 MCP 服务器（loopback + bearer token），外部客户端可在窗口关闭时编辑项目。云模型为可选并逐能力标注；未签名安装包需 macOS 手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行转录、场景检测与节拍检测，原始素材不出机器
- 内置聊天与任意 MCP 客户端（Claude Code、Cursor 等）驱动同一套 30+ 工具
- 时间线 op 日志实现精确撤销、崩溃恢复与 headless 编辑
- 导出预设 TikTok/YouTube 等，硬件编码（VideoToolbox/NVENC/QSV/AMF），支持 OTIO 交接 Resolve/Premiere/FCP

## 适用场景

- 把口播素材自动去停顿并生成逐词字幕
- 按音乐节拍网格自动对齐剪辑点
- 通过自己的 agent 或 Claude Code 远程驱动项目剪辑
- 剪辑成片后以 OTIO 交给 Resolve/Premiere 精修

## 场景标签

 · 领域:音视频创作工具

## 证据(README 行号)

> L3: ### Chat-to-edit video editing. Local-first. Open source.
> L30:  detection run on your machine (whisper.cpp, ffmpeg, local ONNX). Cloud models are
> L35: - **One tool set, every interface.** The built-in chat and any MCP client (Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "rakesh0x/OpenCardboard 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-21", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 106 --> 112
    line [107, 108, 107, 110, 111, 111]
```

2026-12-04 107 → 2027-01-02 111（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bcd3f05ec4ee` · [字段定义](../../DATASET.md)*
