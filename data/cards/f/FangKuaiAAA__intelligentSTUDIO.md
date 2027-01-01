# FangKuaiAAA/intelligentSTUDIO

⭐ 17 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/FangKuaiAAA/intelligentSTUDIO) · 个人维护 · 中文 README

**Windows 系统级 AI 助手：Agent 操控系统 + 图像/写作/通知功能集**

基于 Electron + Python FastAPI + .NET WinUI3 的 Windows 系统级 AI 助手软件。核心为 Dony Agent（ReAct 模式，快速/任务两种模式），通过 Function Calling 与 Windows API、Shell、UIA 控件树、MCP 执行系统操作；附带视觉智能、书写辅助、通知摘要与智能勿扰（bge-small-zh + Qwen2.5-0.5B 本地 ONNX 推理）、照片编辑（SAM 消除、扩展、单图 3D 重构）、图乐园生图、Edge 扩展与 Office 插件。安装版内置全部运行时与本地模型；源码需 Node 18+、Python 3.10+、.NET 8 SDK。模型接口由用户在配置中填写 API 地址与密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Dony Agent 以 Windows UIA 控件树为首选执行路径，支持语义点击与任务规划
- 通知智能全离线运行：bge-small-zh-v1.5 INT8 重要性判定 + Qwen2.5-0.5B INT4 摘要生成
- 照片编辑器支持 SAM 轮廓消除与单照片 3D 点云重构（WebGPU 推理）
- 提供含模型安装包（4 分卷）与 Office/Edge 插件

## 适用场景

- 用自然语言让助手开关蓝牙/WiFi、管理文件与计划任务
- 框选屏幕区域进行翻译、提取文字与物体识别
- 合并通知摘要并在专注模式下只弹出重要提醒
- 在 Word/Excel/PowerPoint 中使用写作辅助与配图生成

## 场景标签

`AI 助手` `GUI 自动化` `图像生成` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L15: 类 Windows 系统级人工智能助手。将对话、视觉理解、写作、图像与通知能力深度融入 Windows 系统生态，提供接近原生系统能力的本地交互体验。
> L17: 核心助手名为 **Dony**——一个实时唤醒、可操作系统级任务的 Agent，支持快速模式与任务模式，优先通过 Windows API、Shell、MCP 等直接型操作完成任务。
> L34: ||**Dony 系统级助手**|`Alt+Space` 唤醒键入模式、`Alt+D` 唤醒语音模式（通知中心菜单），唤醒动画为类似 Apple 智能的彩虹跑马灯；通过 Function Calling 调用工具，完成文件读写、应

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/intelligentSTUDIO 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2026-12-18", "2027-01-01"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-02 14 → 2027-01-01 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `34d006e80d1d` · [字段定义](../../DATASET.md)*
