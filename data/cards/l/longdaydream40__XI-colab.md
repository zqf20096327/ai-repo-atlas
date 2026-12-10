# longdaydream40/XI-colab

⭐ 6 · Kotlin · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/longdaydream40/XI-colab) · 个人维护 · 中文 README

**把 Google Colab 变成全平台云端 ComfyUI 工作站的控制端**

提供 Windows 桌面端、Android 客户端与同源 Web 控制台三种客户端，通过控制端在 Google Colab 上调度 ComfyUI 实例：支持最多 5 台实例并行、CPU 无卡下载模式、空闲自动关机与余额展示；模型从 Civitai/Hugging Face/HTTPS 直链下载并直写 Google Drive，带文件头校验与 SHA-256 核验。提供声明式插件协议（xicolab-plugin.json）一键部署工作流、模型与自定义节点，并经 /v1/comfy/* 接口对运行中 ComfyUI 做热重启、日志拉取与节点热同步。需要用户自建 Google Drive OAuth 凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多卡并行控制台：单控制端最多同时运行 5 台 Colab 实例
- 一键粘贴 Civitai/Hugging Face/HTTPS 链接下载模型直写 Google Drive，含 SHA-256 与 MD5 校验
- 声明式插件协议一键部署工作流、模型与自定义节点
- /v1/comfy/* 接口支持运行中 ComfyUI 秒级热重启与节点热同步

## 适用场景

- 在 Colab 免费或付费 GPU 上运行 ComfyUI 画图
- 用 CPU 无卡实例低成本批量下载模型到 Google Drive
- 多设备（Windows/Android/浏览器）共享同一云端 ComfyUI 工作站
- 通过插件包一键复用他人的工作流与节点配置

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  把 Google Colab 变成你的全平台云端 ComfyUI 工作站 Windows 桌面端 · Android 客户端 · 同源 Web 控制台 · 支持免服务器本机直连、一行命令 Linux 部署与 AI Agent 热重
> L40: - **代码化 / AI Agent 热重载调优 ComfyUI**：支持通过 `/v1/comfy/*` 接口对运行中的云端 ComfyUI 进行不释放 GPU 的秒级热重启、拉取实时日志、热同步自定义节点代码与配置、`cons
> L116: > **不想搭服务器？** 直接下载 `XIcolab-Windows-x64.exe` 或 `XIcolab-Android.apk`，在 **设置 → 运行模式** 中切换为 **本机直连（免服务器）** 并导入你的 `dr

## 星数曲线

```mermaid
xychart-beta
    title "longdaydream40/XI-colab 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-10"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-11-30 4 → 2026-12-10 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `bdd974123b69` · [字段定义](../../DATASET.md)*
