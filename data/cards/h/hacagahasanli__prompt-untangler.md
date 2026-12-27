# hacagahasanli/prompt-untangler

⭐ 3 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hacagahasanli/prompt-untangler) · [官网](https://hacagahasanli.github.io/prompt-untangler/) · 个人维护

**Mac/Windows 菜单栏小工具：把草稿提示词改写为结构化提示词**

常驻屏幕顶部的剪贴板改写工具：用户复制一段粗糙草稿，按全局快捷键 ⌃⌥D / Ctrl+Alt+D 调出，应用通过用户已有的 Claude Code 登录调用 Claude 将其改写为结构化提示词，回车粘贴。支持游戏/开发/文案等领域术语分类改写、多语言输入与可选输出语言、代码块原样保留、敏感 token 的占位符替换（模式匹配）。依赖 Claude Code 且消耗用户自身用量；Mac 需本机编译，Windows 提供未签名 exe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局快捷键触发的剪贴板提示词改写流程（复制→快捷键→粘贴）
- 按领域分类改写术语（gaming/development/copywriting），可单次或持久切换
- 敏感 token/密钥发送前替换为占位符，完成后还原
- 可缩至菜单栏小球常驻，不抢占焦点，支持终端管道调用

## 适用场景

- 把随手写的需求草稿整理成 AI 助手可直接执行的提示词
- 团队里不同职业（游戏/开发/文案）按行业术语改写提示词
- 在 Claude Code 订阅额度内日常批量打磨提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: Prompt Untangler is a tiny app for Mac and Windows that turns your rough notes into a prompt an AI assistant can act
> L43: On both systems you need Claude Code, installed and signed in, with access to Claude Opus 5.6.

## 星数曲线

```mermaid
xychart-beta
    title "hacagahasanli/prompt-untangler 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `47bb088674f6` · [字段定义](../../DATASET.md)*
