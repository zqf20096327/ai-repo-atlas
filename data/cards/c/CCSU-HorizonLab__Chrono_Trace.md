# CCSU-HorizonLab/Chrono_Trace

⭐ 29 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/CCSU-HorizonLab/Chrono_Trace) · 组织维护 · 中文 README

**微信 PC 4.x 聊天记录本地分析与 AI 沟通建议桌面工具**

基于 PyWebView + Vue 3 + Python 的 Windows/Linux 桌面应用，读取本地微信 4.x 加密数据库（密钥捕获后解密导入 SQLite），提供历史分析（情绪、互动、四维+LLM 好感度评分、关系章节分段、大五人格演变）、聊天记录导出（TXT/CSV/HTML）、实时监听与 LLM 回复建议、按联系人维护的 RAG 长期记忆（事实抽取、演变链、纠错闭环）。面向处理自己拥有权限的微信聊天数据的个人用户。限制：以 PolyForm Noncommercial 授权，单人聊天为主，不支持多会话并发监听。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 密钥双链路捕获（只读内存扫描 + 登录捕获）与增量导入
- 四维+LLM 好感度评分与风险预警双证据判定
- 按联系人 RAG 长期记忆：事实抽取、演变链与纠错闭环
- 实时监听生成 LLM 沟通建议，远程模型发送前脱敏

## 适用场景

- 导出并本地分析自己的微信聊天记录
- 获得 AI 生成的回复方向建议
- 对聊天记录自然语言提问并溯源引用
- 维护联系人长期记忆辅助沟通

## 场景标签

`RAG` `Agent 记忆` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5: > 面向微信 PC 4.x 聊天记录的本地分析与实时辅助桌面工具——数据不出本机。
> L27: Chrono Trace 是一个基于 `PyWebView + Vue 3 + Python` 的 Windows / Linux 双平台桌面应用，围绕微信聊天数据提供三条主链路：
> L30: - 实时监听与 AI 沟通建议

## 星数曲线

```mermaid
xychart-beta
    title "CCSU-HorizonLab/Chrono_Trace 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 21 --> 30
    line [22, 24, 25, 27, 29, 29]
```

2026-12-03 22 → 2027-01-01 29（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2c14eecb998a` · [字段定义](../../DATASET.md)*
