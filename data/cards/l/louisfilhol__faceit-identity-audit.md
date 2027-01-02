# louisfilhol/faceit-identity-audit

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/louisfilhol/faceit-identity-audit) · [官网](https://louisfilhol.github.io/faceit-identity-audit/) · 个人维护

**给 CS2/FACEIT 玩家比对两局比赛录音声纹、追查被禁选手小号**

本地运行的网页工具：上传两场 CS2 比赛录像，各选一名玩家，应用从 demo 中按玩家分轨提取音频，经可选 Silero VAD、SpeechBrain ECAPA 声纹嵌入与相似度阈值判定，输出 same/different/unclear 与可回放的音频片段；另一模块监控被禁选手的公开 FACEIT 好友列表快照差异，排序疑似新账号并可发 Discord 通知。单用户 localhost 架构，数据存 SQLite，判为线索而非证据，玩家可 opt-out 声纹存储。仅支持 Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SpeechBrain ECAPA 声纹嵌入 + 阈值判定，输出 same/different/unclear
- 好友列表快照 diff 排序疑似新账号，支持 Discord webhook 通知
- 限制阈值在公开语音数据集上测量（3s 语音陌生人误判 0.1%）
- 本地优先：绑定 127.0.0.1，声纹与快照存本地 SQLite

## 适用场景

- 比对两个 FACEIT 账号在比赛中的语音是否为同一人
- 监控被禁选手好友列表，找出其朋友新加的可疑账号
- 在本地离线环境缓存模型后做语音比对

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L46: - **Applied ML integration:** CS2 voice extraction, optional VAD, SpeechBrain
> L90: |Voice identity linker|Extracts per-player audio, creates speaker embeddings, and answers `same`, `different`, or `
> L100: Linux x86_64, Python 3.11 or 3.12, and Node.js 20+ are required for the

## 星数曲线

```mermaid
xychart-beta
    title "louisfilhol/faceit-identity-audit 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `26dbc7974593` · [字段定义](../../DATASET.md)*
