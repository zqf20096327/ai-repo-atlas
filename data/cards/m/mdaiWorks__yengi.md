# mdaiWorks/yengi

⭐ 22 · C# · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/mdaiWorks/yengi) · [官网](https://youtu.be/l0tdhvCmwNI) · 个人维护

**Windows 桌面 AI IDE：本地路由模型驱动代码、3D 与游戏引擎代理**

基于 .NET 10 WPF 的 Windows 桌面 AI IDE，以 Plan→Tool Call→Verification→Auto-Fix 的自治代理循环在工作区执行任务。提供 Code IDE、Image Generation Studio、Blender 3D Copilot、Unity Copilot 四种模式，内置 1.5B 微调本地路由模型（约 940 MB GGUF）、39 个原生代理工具、自愈构建验证，以及经 JSON-RPC 与 Blender/Unity 双向联动和视口截图视觉修正。支持 Ollama 本地模型与自有 API key 接入，声明不收集代码与提示数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.5B 微调本地路由模型覆盖全部 IDE 原生工具
- Plan→Tool Call→Verification→Auto-Fix 自愈代理循环
- Blender/Unity 实时 JSON-RPC 集成与视口快照视觉修正
- 本地优先：Ollama 本地模型或自有 API key，遥测可关闭

## 适用场景

- 在 IDE 中用自然语言驱动代码生成与构建修复
- 通过对话让 AI 生成与修正 Blender 场景和 Unity 脚本
- 不依赖单一云厂商，用本地模型保持数据在本机
- 自动化浏览器操作与应用商店资源上传发布

## 场景标签

`代码生成` `编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L17: **Yengi is a free, open-source Windows desktop AI IDE powered by .NET 10 (LTS). It combines local LLMs (Ollama, Qwe
> L33: Yengi goes beyond a standard AI chat box. It runs an end-to-end **Plan → Tool Call → Code Mutation → Verification →
> L85: - 🎛️ **4 Specialized Development Modes**: **Code IDE**, **Image Generation Studio**, **Blender 3D Copilot**, and **

## 星数曲线

```mermaid
xychart-beta
    title "mdaiWorks/yengi 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-22 21 → 2026-12-21 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `124ec0db20d1` · [字段定义](../../DATASET.md)*
