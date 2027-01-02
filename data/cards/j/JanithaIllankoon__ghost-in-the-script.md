# JanithaIllankoon/ghost-in-the-script

⭐ 10 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/JanithaIllankoon/ghost-in-the-script) · [官网](https://janithaillankoon.dev/ghost-in-the-script/) · 个人维护

**Windows 隐藏提词器：对录屏工具不可见，语音/手势控制**

基于 Tauri（Rust+Node.js）构建的 Windows 桌面提词器，悬浮于幻灯片上方并对 Panopto、Zoom、Teams、OBS Studio 等支持的录屏工具保持不可见。支持三种滚动模式（定速、语音触发、跟随朗读），语音识别用本机运行的 Vosk，2.0 版新增摄像头手势控制、Android 手机遥控，以及通过本地 Ollama 模型起草/编辑讲稿的实验性 Assistant。提供 exe 安装包，数据全部留在本地；仅支持 Windows 10 2004+/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Recording Protection 使窗口对受支持的录屏/会议工具不可见
- 语音识别由本机 Vosk 运行，可换语言模型
- 摄像头手势控制提词器（摊手暂停、竖拇指调速、捏合缩放等）
- 实验性 Assistant 通过本地 Ollama 模型起草与格式化讲稿

## 适用场景

- 录制网课或演示视频时在镜头前读稿且录屏中不出现提词器
- 无手可用的演示场景用语音或手势控制滚动
- 会议录屏中保护演讲备注不被共享出去

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A Windows teleprompter that floats above your slides and keeps your script out of supported screen recordings.
> L25: - **Assistant** drafts and formats scripts with a local Ollama model. It's experimental.
> L105: 1. Open **Assistant** in the sidebar and follow the setup panel to install Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "JanithaIllankoon/ghost-in-the-script 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c1d7c9f19983` · [字段定义](../../DATASET.md)*
