# AKDworks/Synapane

⭐ 8 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AKDworks/Synapane) · 个人维护

**本地 llama.cpp 模型的 Windows 桌面聊天界面**

基于 React 19 + TypeScript + Node.js 24 的 Windows 桌面/浏览器应用，为本地运行的 llama.cpp 模型提供聊天界面。自动下载 llama.cpp 构建与模型、启动 llama-server、监控显存并在关闭时卸载模型。功能包括流式聊天（含思考深度调节、PDF/Word/图片附件）、离线 HTML/SVG 工件面板、生成 PowerPoint/Word/Excel 文档、带三档权限模式的文件 Agent，以及项目工作区。消息与文件不离开本机，无需云服务或订阅，仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动管理 llama.cpp：下载构建与模型、启动 llama-server、显存监控与自动卸载
- 附件支持 PDF（含扫描件）、Word、图片与文件夹，mmproj 多模态模型识别图像
- 工件面板离线运行 HTML/SVG，模型点状修改并保留版本历史
- Agent 三档权限模式（询问/自动/完全访问），改动可一键回滚

## 适用场景

- 无网络环境下在本地 GPU 上运行 GGUF 模型聊天
- 让本地模型读写项目文件夹并运行 PowerShell 命令
- 从聊天生成并预览 PPT、Word、Excel 文档
- 在面板中生成并离线运行 HTML 页面和小游戏

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  Лёгкий интерфейс для локальных нейросетей на llama.cpp. Чат, артефакты, документы, проекты и агент, который работае
> L21: Synapane работает с нейросетью на вашей видеокарте. Сообщения и файлы не покидают компьютер, облако, аккаунты и под
> L93: Synapane состоит из интерфейса и фонового помощника на Node.js. Помощник управляет llama-server, хранит чаты и выпо

## 星数曲线

```mermaid
xychart-beta
    title "AKDworks/Synapane 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 10
    line [4, 9, 8]
```

2026-12-17 4 → 2026-12-19 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `53bde0559798` · [字段定义](../../DATASET.md)*
