# 1433223qqq-wbz/zhudong-workbuddy

⭐ 36 · PowerShell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/1433223qqq-wbz/zhudong-workbuddy) · 个人维护 · 中文 README

**为 WorkBuddy 安装「诛冬」人格与 hook 配置的脚本安装包**

面向 WorkBuddy 5.x（Windows 10/11 与 macOS）的纯脚本配置安装器，不改主程序，只写入 ~/.workbuddy 下的人格文件、输出风格、记忆与 agent 配置，并在 settings.json 注册 SessionStart/UserPromptSubmit 两条 hook。载荷以 SHA256-CTR 流加密加 HMAC 校验封装，内嵌零宽字符水印标识构建版本；提供一键安装/卸载/体检脚本与备份回滚。README 附免责声明，声明不提供服务器或接口，账号与平台条款风险由使用者承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人格/hook/output-style/memory/agent 五通道写入配置
- 载荷加密（SHA256-CTR + HMAC-SHA256）并嵌零宽字符水印
- 提供一键安装/卸载/检查脚本，配置文件留 *.bak 备份
- 支持 Windows PowerShell 与 macOS bash 双平台安装

## 适用场景

- 给 WorkBuddy 换一套自定义人格与系统提示词配置
- 需要带校验与卸载回滚的提示词包分发
- 通过 hook 在每轮对话注入固定契约文本

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: 给 **WorkBuddy 5.x**（Windows 10/11 + macOS）装一套「诛冬」人格与运行契约的**纯脚本安装包**。
> L28: |2|hook|`~/.workbuddy\zhudong\hook.ps1`（+ `hook.sh`）、`kernel.md`、`reminder.md`|高|`settings.json` 写两条：`SessionStart`

## 星数曲线

```mermaid
xychart-beta
    title "1433223qqq-wbz/zhudong-workbuddy 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 37
    line [19, 21, 22, 24, 25, 26, 28, 30, 32, 34, 33, 35, 36, 36]
```

2026-11-20 19 → 2026-12-19 36（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `09f31d32a182` · [字段定义](../../DATASET.md)*
