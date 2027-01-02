# aslamanver/textwatcher

⭐ 3 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/aslamanver/textwatcher) · [官网](https://aslamanver.github.io/textwatcher/) · 个人维护

**给 Mac 用户的任意应用内拼写语法纠正工具**

后台运行的 macOS 应用：监听键盘输入，检测到句末输入 `.,` 后，将所在段落（最多 1,200 字符）发送到 Google Gemini API 纠正拼写与语法，并原位替换文本、保留语言与语气。用户需自备 Gemini API key，key 存于 Keychain。支持系统级辅助功能权限，可在含终端应用和 Google Docs 的大多数应用中使用；提供 `tw` 命令行（如用于 git commit 消息）与暂停/恢复控制。应用已签名但未经 Apple 公证，故官方建议通过安装脚本或 Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 Mac 应用内输入 `.,` 触发整段拼写语法纠正
- 使用用户自备的 Gemini API key，无中间服务器
- key 存于 Keychain，忽略密码字段与 1Password/Bitwarden 等密码管理器
- 提供 `tw` 命令行，可与 git commit 等流程配合

## 适用场景

- 在任意应用里写英文时快速纠正拼写和语法
- 用 `tw` 命令写规范的 git commit 消息
- 在 Google Docs、浏览器和终端中做文字润色

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Fix your spelling and grammar in any Mac app. Type `.,` after your text, and TextWatcher corrects the paragraph in p
> L11: It runs in the background and uses Google's Gemini to correct the text. You need your own Gemini API key.
> L43: Type `.,` at the end of a sentence or paragraph. TextWatcher corrects the whole paragraph and removes the `.,`.

## 星数曲线

```mermaid
xychart-beta
    title "aslamanver/textwatcher 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `221d7db0acb7` · [字段定义](../../DATASET.md)*
