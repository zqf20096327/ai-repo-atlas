# mzyazuan12/glide

⭐ 4 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mzyazuan12/glide) · 个人维护

**macOS 语音控制电脑的 AI Agent：说一句话即操作真实应用**

面向 macOS 13+ 的开源语音/文字电脑操作工具：按住右 Option 键说话，模型逐行写出命令，每行写入即执行，屏幕画面与语音实时送入模型；支持打断补充、半路提问、Notch 内 Undo 撤销、本地麦克风持续监听与 NVIDIA Parakeet 本地语音识别。通过 Claude Code、Codex 或自有 API key 接入模型，自身免费、模型用量计费由用户的 AI 套餐承担。安装提供 curl 安装脚本与 Releases 下载包，源码构建需 Xcode 命令行工具与 Node 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 边说边执行：模型逐行输出命令，每行写入即刻运行
- Notch 内 Undo 撤销上一任务，发送/付款/删除前出现确认卡片
- Parakeet 本地语音识别（约 0.2 秒首词），语音不出本机
- 可读应用菜单学习快捷键，自带 9 种指针样式

## 适用场景

- 用语音让 Mac 代办：回邮件、填表单、整理文件与文件夹
- 让 AI 指着屏幕讲解设置在哪里
- 长任务中途补充指令或改变做法，事后一键撤销

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Control your Mac by voice, with the AI you already have.**
> L28: It works with Claude Code, Codex and other AI tools you already have, or with a key of your own.
> L63: - **It acts while you talk.** The model writes one command per line, and each line runs the moment it is written. W

## 星数曲线

```mermaid
xychart-beta
    title "mzyazuan12/glide 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `abf074b2e65d` · [字段定义](../../DATASET.md)*
