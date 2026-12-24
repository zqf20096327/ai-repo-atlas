# kingcharleslzy-ai/deepfall

⭐ 31 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kingcharleslzy-ai/deepfall) · [官网](https://github.com/kingcharleslzy-ai/deepfall/releases/latest) · 个人维护 · 中文 README

**专为 DeepSeek 打造的 Mac/Windows 桌面 AI 助手，语音操控跨应用干活**

开源桌面应用：按 ⌥/Alt + 空格语音或打字下指令，由 DeepSeek Flash 看屏幕截图并控制键鼠，跨应用（浏览器、WPS、Finder 等）执行任务。机制上先用苹果原生文字识别把屏幕元素坐标整理后交给模型，优先后台点击提速；独立 DSH 后台进程与日常环境隔离，零监听端口，密钥存系统钥匙串。面向希望用中文自然语言做桌控自动化的 Mac/Windows 个人用户，双端提供安装包，国内可免代理安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音/打字指令驱动，跨应用点击、输入、核对，支持中途改口与叫停
- 苹果原生 OCR 预标注屏幕坐标，后台点击与动作合并提速
- 独立 DSH 后台进程隔离，零监听端口，密钥存系统钥匙串/凭据管理器
- 可选「办公文档直编」扩展直接在文件层批量改 Word/Excel/PPT

## 适用场景

- 说一句话让 AI 跨浏览器和 WPS 搜图做 PPT、填表算账
- 批量整理下载文件夹、整理文件
- 读屏问答：让 AI 看当前窗口表格并回答
- 批量点名修改 docx/xlsx/pptx 办公文件

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  按一下 ⌥ + 空格 （Windows 是 Alt + 空格 ），说句话或打几个字。DeepSeek Flash 看着你的屏幕，跨应用替你把事做完。
> L24: - **专为 DeepSeek Flash 调优的中文桌控。** 中文界面，直接说中文就行；只围着这一个模型打磨：点得准、跑得快，你一接手它就让。

## 星数曲线

```mermaid
xychart-beta
    title "kingcharleslzy-ai/deepfall 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 33
    line [7, 12, 15, 27, 28, 31]
```

2026-12-19 7 → 2026-12-24 31（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `99f260ff6886` · [字段定义](../../DATASET.md)*
