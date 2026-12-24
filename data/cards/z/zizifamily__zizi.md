# zizifamily/zizi

⭐ 4 · HTML · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/zizifamily/zizi) · [官网](https://zizifamily.com) · 组织维护

**Mac 上离线运行的免费家庭助理，数据不出本地**

运行在家庭 Mac 上的离线助理，整合 EduPage 校务、家庭日历与联系人、带照片的家庭指南、Home Assistant 供暖控制、应急手册、离线 Wikipedia，并支持斯洛伐克语/捷克语/英语语音。语言模型本地运行，不向云端发送家庭数据。核心是本地 SQLite 家庭记忆库，含成员身份识别（人脸/语音置信度）、SQL 权限规则、软删除与审计日志、带审批流程的数据导入，以及通过一次性配对码绑定的 PWA 应用。标注 Beta，要求 Apple silicon（建议 64 GB）与 macOS 15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 SQLite 家庭记忆库，含身份置信度分级与 SQL 权限规则
- 每个操作写入 audit_log，删除为软删除并保留历史
- 数据导入需显式 --approve 审批，记录来源与验证状态
- 语音使用 mlx-whisper 与 Piper（sk_SK-lili）本地模型

## 适用场景

- 在家中 Mac 上私有管理日程、学校信息与家庭联系人
- 通过 Home Assistant 控制家庭供暖
- 儿童可用本机离线查询 Wikipedia
- 家长审批并导入家庭成员资料记录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Zizi is a free, offline family assistant that lives on a Mac at home: school (EduPage), family
> L7: offline Wikipedia, voice in Slovak, Czech and English. The language model runs on the Mac; nothing
> L8: about the family goes to a cloud. Beta.

## 星数曲线

```mermaid
xychart-beta
    title "zizifamily/zizi 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `35be5603de67` · [字段定义](../../DATASET.md)*
