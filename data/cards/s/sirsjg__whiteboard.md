# sirsjg/whiteboard

⭐ 3 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/sirsjg/whiteboard) · 个人维护

**本地优先的 Mac 白板应用，支持 iPad/iPhone 局域网同步与手写转文字**

基于 Tauri 2 构建的 macOS 本地白板应用：支持鼠标/触控/Apple Pencil 六色绘制、套索选择、图片粘贴拖入、分节与多白板组织，通过局域网与 iPad/iPhone 实时同步（QR 连接）。画板保存在本机，无账号与云服务。手写识别使用 Apple Vision 在本地运行，可选回退到已安装的本地 Ollama 视觉模型，不自动下载模型。提供 Homebrew cask 安装，macOS 13.5+，支持 Apple Silicon 与 Intel。无登录与访问控制，仅面向可信局域网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 局域网内 iPad/iPhone 与 Mac 实时同步绘制（QR 码连接）
- 手写转文字：Apple Vision 本地识别 + 可选本地 Ollama 视觉模型回退
- 本地优先存储，无账号、订阅或云服务
- Homebrew 签名公证安装，含 Apple Silicon 与 Intel 构建

## 适用场景

- 用 Apple Pencil 在 iPad 上实时画到 Mac 的白板上
- 整理项目笔记、草图与图片素材并导出 PNG 或备份
- 在无网络云端依赖的环境下做手写笔记转文字

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5:  A local whiteboard for your Mac, with live iPad and iPhone sync.
> L22: Whiteboard is a simple place to draw, paste images, make notes, and organise projects into sections. Open it as a M
> L67: The app stores boards under `~/Library/Application Support/local.steve.whiteboard/data`. Recognition runs on the Ma

## 星数曲线

```mermaid
xychart-beta
    title "sirsjg/whiteboard 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `2b524b0973fa` · [字段定义](../../DATASET.md)*
