# Alice5412/wechat-message-completion

⭐ 4 · Rust · MIT · 推送 2026-11-22 · [GitHub](https://github.com/Alice5412/wechat-message-completion) · 个人维护 · 中文 README

**Windows 微信输入框的 AI 消息补全托盘工具**

面向 Windows 64 位桌面微信的 Rust 托盘程序：在微信输入框按 Ctrl+Alt+空格调用自定义模型接口生成灰色建议，Tab 填入草稿；输入框为空时写回复、有文字时续写。聊天历史默认用内置 OCR 模型读屏获取，可选配合仓库自带的 weflow-local 本机服务直接解密读取微信 4.x 数据库以取完整历史。仅支持 OpenAI 兼容流式 Chat Completions 接口，只读单聊会话，需从源码构建。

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

- 快捷键触发灰字建议、Tab 填入，空框写回复/有字续写两种模式
- 内置 PP-OCRv6 Tiny OCR 读屏获取聊天历史，无需额外服务
- 可选 weflow-local 本机服务解密读取微信 4.x 完整历史
- 支持任意 OpenAI 兼容流式接口与从本人历史生成回复风格提示词

## 适用场景

- 在微信私聊中快速生成或续写回复草稿
- 用本人历史消息让补全贴合个人回复风格
- 不启动额外服务时靠 OCR 读屏提供上下文

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Windows 64 位桌面微信的 Rust 托盘程序。在微信输入框按 `Ctrl+Alt+空格` 生成一条灰色建议，按 Tab 填入草稿。输入框为空时写回复，有文字时续写。打字或切换会话会收起建议。
> L15: 模型接口需支持 OpenAI 兼容的流式 Chat Completions。
> L19: 默认自带 OCR，不装任何服务也能用：勾选「允许读屏获取聊天历史」（默认开启）时，程序用 `assets/ocr/` 的模型识别微信窗口当前显示的消息，条数不够就向上翻页补读，用完恢复原视图。只覆盖窗口内的消息，图片和语音读不到。

## 星数曲线

```mermaid
xychart-beta
    title "Alice5412/wechat-message-completion 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-27 3 → 2026-12-06 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-27 · 置信度 high · 依据 README sha `a494b0d263d7` · [字段定义](../../DATASET.md)*
