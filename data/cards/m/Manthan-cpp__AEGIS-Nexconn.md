# Manthan-cpp/AEGIS-Nexconn

⭐ 11 · Python · 推送 2026-11-20 · [GitHub](https://github.com/Manthan-cpp/AEGIS-Nexconn) · 个人维护

**为家暴/危机幸存者提供伪装成计算器的零痕迹求助端**

面向受监视环境下的家暴与危机幸存者的 Web 应用：前端伪装为可正常使用的计算器，输入密钥 PIN 解锁；提供印度法域的法律咨询机器人（BNS/BNSS/PWDVA 语料 RAG）、情感陪伴、健康/法医指导、LSB 隐写 SOS 图片生成、离线 SQLite 邮件队列与 WebRTC 语音桥。通过 SerpAPI 实时检索本地 DLSA 等机构联系方式，查询前做 PII 清洗与政府域名白名单过滤；多数会话零持久化，Escape 键触发 <16ms 快速退出。技术栈为 Next.js 前端 + FastAPI 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算器伪装与 <16ms 一键退出（清内存、断连接、还原界面）
- SerpAPI 实时检索印度 DLSA/一站式中心联系方式，带 PII 清洗与 .gov.in 域名白名单
- LSB 隐写将 GPS 与求救元数据嵌入普通图片
- 法律/健康助手零持久化会话，情感陪伴记忆为默认关闭的 opt-in

## 适用场景

- 被监视设备环境下匿名查询家暴法律救济途径与本地援助机构联系方式
- 通过隐写图片向信任的联系人发送隐蔽求救信号
- NGO/接线员解码幸存者发来的隐写图片并按严重度分诊
- 断网时队列求助邮件，恢复联网后自动发出

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L10: **A covert, zero-trace safety companion and crisis intervention sanctuary disguised as an ordinary calculator.**
> L48: Standard Retrieval-Augmented Generation (RAG) relies on static vector stores containing legal acts like the **Bhara
> L99: ### 4. 💬 AI Emotional Companion (Trauma-Informed & Consensual Memory)

## 星数曲线

```mermaid
xychart-beta
    title "Manthan-cpp/AEGIS-Nexconn 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2027-01-01 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d69b0821d794` · [字段定义](../../DATASET.md)*
