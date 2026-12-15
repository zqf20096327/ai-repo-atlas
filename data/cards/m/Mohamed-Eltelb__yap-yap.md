# Mohamed-Eltelb/yap-yap

⭐ 3 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Mohamed-Eltelb/yap-yap) · [官网](https://yapyapapp.site) · 个人维护

**桌面语音听写工具：按键说话，文字与翻译输入到光标处**

开源 Electron 桌面应用，通过全局快捷键触发三种模式：听写（清理语气词与标点后输入到光标处）、翻译、任意提问。语音转写与文本编辑可分别配置不同服务商，也可连接自建的 OpenAI 兼容服务器完全本地运行，无需账号订阅。提供编辑程度分级（None/Light/Medium）、个人词典、常用短语片段、按应用区分的写作风格，以及从 Wispr Flow/Typeless 导入数据。历史与录音存于本地，密钥本地存储且无应用层加密。Windows x64 已测试，macOS/Linux 为实验性构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 听写/翻译/提问三种快捷键模式，结果自动粘贴到光标处
- 转写与文本清理可分别选择服务商，支持自建 OpenAI 兼容服务器
- None/Light/Medium 三档编辑程度，支持个人词典与片段
- 从 Wispr Flow 或 Typeless 一键导入词典、片段与历史

## 适用场景

- 在笔记或邮件应用中按快捷键语音输入并自动整理文字
- 口头将消息翻译成目标语言
- 对着选中文本提问以改写措辞

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Free, open-source voice dictation for your desktop. Bring your own AI keys. Windows, macOS and Linux.
> L11: - **Your keys, your models.** Pick one provider to transcribe and another to edit, or run fully local with an OpenA
> L54: |Task|Built-in connections|

## 星数曲线

```mermaid
xychart-beta
    title "Mohamed-Eltelb/yap-yap 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3eefca572fc5` · [字段定义](../../DATASET.md)*
