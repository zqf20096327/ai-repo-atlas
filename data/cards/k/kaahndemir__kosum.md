# kaahndemir/kosum

⭐ 4 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kaahndemir/kosum) · 组织维护

**让 42 学生在本机用 Bilge 模型执行文件与编译任务的桌面端**

面向 42 伊斯坦布尔/科贾埃利学生的开源桌面应用，基于 OpenCode 引擎，为土耳其 TÜBİTAK BİLGEM 的 Bilge 模型提供工具调用能力：读写所选文件夹文件、执行编译与 git/归档命令、语法检查、英文 subject 摘要为土耳其语，以及使用 27B 翻译模型做土英互译。为小模型自定义了纯文本工作语言，并用 1,692 个学生任务样本微调；模型在俱乐部服务器上运行，本地无需 GPU。仅限 42 主校区账号登录，73 项学生任务基准总分 152/219。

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

- 基于 OpenCode 引擎，为 Bilge 模型提供文件读写与命令执行工具
- 自定义纯文本工作语言与错误回传重试机制（sunucu/blok.mjs）
- 模型运行在俱乐部服务器，本地无需显卡，支持 Windows/Mac/Linux
- 提供 CLI（kosum sor / kosum cevir）与 73 项学生任务基准测量

## 适用场景

- 让 Bilge 修正 C 文件里的死循环并自行编译运行验证
- 把英文 subject 文本摘要成土耳其语
- 土耳其语与英语之间的文本翻译

## 场景标签

`编码 Agent` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L3:  TÜBİTAK BİLGEM'in yapay zekâ modeli Bilge'ye bilgisayarında iş yaptıran açık kaynak masaüstü uygulaması.
> L22: Koşum, Bilge'ye bilgisayarında iş yapabileceği araçları verir. İngilizcede bu tür uygulamalara *harness* deniyor. "
> L98: Koşum, açık kaynak OpenCode motorunun üzerine kurulu. Bilge'nin bu motorla iş yapabilmesi için şunları ekledik:

## 星数曲线

```mermaid
xychart-beta
    title "kaahndemir/kosum 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e726cb967071` · [字段定义](../../DATASET.md)*
