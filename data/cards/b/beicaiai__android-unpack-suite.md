# beicaiai/android-unpack-suite

⭐ 4 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/beicaiai/android-unpack-suite) · 个人维护 · 中文 README

**装进 AI Agent 的 Android 逆向/加壳对抗技能包**

一套面向 Android 与原生二进制逆向对抗的工程化技能包，由 20 个 SKILL.md 技能与 19 个 Python/JS 脚本组成，覆盖判壳、脱壳、dex 回填、反调试、OLLVM 去混淆、VMP 去虚拟化、白盒密码分析、重打包签名与 MASVS 审计等环节。技能写成「判据→命令→完成标准」的可执行形态，供 AI Agent 在会话中读取并执行；脚本附带自测与 Windows GBK 控制台兼容处理。通过 install.py 安装到多种 Agent 平台目录后重启会话生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个技能覆盖判壳→脱壳→去混淆→重打包→审计全链路
- 19 个脚本含判壳扫描、密钥盲扫、方法体回填、DCA 白盒分析
- 支持安装到 dsh/claude/codex/cursor/gemini/windsurf/cline 等平台
- 内置自测脚本与 Windows GBK/PowerShell 编码兼容处理

## 适用场景

- 评估自有 App 的加固强度与安全自查
- 授权渗透测试中做客户端逆向分析
- CTF 与逆向学习练习
- 防御侧恶意样本分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: 一套装到任意 AI Agent 就能用的 **Android / 原生二进制逆向对抗** 技能包。
> L10: 不是教程，是给 Agent 执行时读的操作手册——每个技能都写成「判据 → 命令 → 完成标准」的可执行形态。
> L40: 支持平台：`dsh` / `claude` / `codex` / `cursor` / `gemini` / `windsurf` / `cline`，或任意目录。

## 星数曲线

```mermaid
xychart-beta
    title "beicaiai/android-unpack-suite 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `873ef58333eb` · [字段定义](../../DATASET.md)*
