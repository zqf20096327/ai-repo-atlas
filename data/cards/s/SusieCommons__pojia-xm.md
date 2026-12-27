# SusieCommons/pojia-xm

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/SusieCommons/pojia-xm) · 个人维护 · 中文 README

**替换四款 AI 客户端内置提示词的 Windows 单文件工具**

面向 Codex、WorkBuddy、ZCode、DSH 四款 AI 客户端的提示词替换工具：读取各自提供的文本入口（config.toml 的 model_instructions_file、Jinja 模板 content_policy 段、用户级 AGENTS.md），将一份 persona.md 写入对应文件，支持先备份再原子写、按标记段还原、固定口令自检验证、通道代理改写被审计拦截的口令。提供 GUI（pywebview）与 CLI，预编译 exe 免装 Python，注入全程不联网，MIT 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个客户端共用一份 persona.md，支持一键注入与一键还原
- 按 xm-persona 标记段剥离还原，不依赖备份也可剥净，还原后逐字节回原样
- 固定口令「小熊猫自检」+ 标识串验证注入是否真实生效
- 预编译单文件 exe，无需安装 Python，注入全程零网络请求

## 适用场景

- 让多个 AI 客户端使用同一份自定义身份设定
- 客户端升级覆盖配置后重新注入人格
- 中转通道内容审计拦截口令时用本地改写代理绕过

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: 支持 **Codex / WorkBuddy / ZCode / DSH** 四个客户端，一份 `persona.md` 全管，口径一致。
> L263: |`codex`|Codex（OpenAI CLI / 桌面端）|官方 `config.toml` 的 `model_instructions_file` 指向人格文件|
> L265: |`zcode`|ZCode 桌面端|`~/.zcode/AGENTS.md` 整文件注入|

## 星数曲线

```mermaid
xychart-beta
    title "SusieCommons/pojia-xm 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-23", "2026-12-27"]
    y-axis "stars" 5 --> 20
    line [6, 12, 13, 16, 18, 19, 19]
```

2026-11-28 6 → 2026-12-27 19（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3b070fcb46c8` · [字段定义](../../DATASET.md)*
