# ognistik/macrowhisper

⭐ 232 · Swift · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ognistik/macrowhisper) · 个人维护

**macOS 上 Superwhisper 语音听写结果的自动化助手**

监听 Superwhisper 保存的录音与转写结果，按语音短语、前台应用、Superwhisper 模式或浏览器 URL 触发后续动作：粘贴/键入结果、打开 URL、运行 macOS 快捷指令、Shell 命令或 AppleScript，并可链式组合。提供后台服务、JSON 配置校验与版本迁移、本地浏览器配置编辑器。要求 macOS 12.4+、Superwhisper 与辅助功能权限；自身不执行语音识别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按语音短语/前台应用/Superwhisper 模式/浏览器 URL 选择动作，带具体度排序
- 支持插入、URL、快捷指令、Shell、AppleScript 五类动作并可链式组合
- 后台服务与本地浏览器配置编辑器（默认绑定 127.0.0.1，带认证链接）
- 配置版本迁移与校验，升级保留不可变备份

## 适用场景

- 听写结果自动粘贴到当前输入框并恢复剪贴板
- 说出 ask google 短语自动打开浏览器搜索
- 听写后自动运行 Shell 命令或 AppleScript 完成工作流
- 用本地编辑器在线调整默认动作与触发规则

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3: Macrowhisper is an automation helper for Superwhisper. Superwhisper turns your voice into text; Macrowhisper watches
> L5: It can paste or type the result, open a URL, run a macOS Shortcut, run a shell command or AppleScript, and chain sev
> L14: - macOS 12.4 or later. This is the deployment target configured for the current macOS executable.

## 星数曲线

```mermaid
xychart-beta
    title "ognistik/macrowhisper 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-18", "2027-01-01"]
    y-axis "stars" 229 --> 233
    line [230, 231, 232, 232]
```

2026-12-03 230 → 2027-01-01 232（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3f7ef5d7342c` · [字段定义](../../DATASET.md)*
