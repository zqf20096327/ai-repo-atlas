# gorkemio/siper

⭐ 3 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/gorkemio/siper) · 个人维护

**给土耳其用户的本地欺诈/钓鱼短信与链接检测工具**

本地运行的土耳其语诈骗防护应用：用户粘贴短信、邮件、链接，或上传最多四张截图、PDF、电话录音，输出安全/可疑/高危判定、0–100 风险分与证据标注；在文本中编号标记说服战术，截图框选可疑区域，录音转写并标记风险片段。链接不联网即完成解析（punycode/同形字/短链/IP 检测）。决策不交给生成模型，来自受限分类模型 clef，本地连接分析与审核信号只能上调风险；说明文本经 schema 校验，失败时回退本地模板。个人数据默认在设备端掩码，仅 EVREN API 调用出网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 风险决策由受限验证的分类模型产生，生成模型仅负责解释文本
- 无网链接解析：punycode、同形字、短链、IP 链接与 Reply-To 不一致检测
- 设备端 PII 掩码与隐藏模式（不落盘、内存保留 15 分钟）
- 面向中小企业的 64 条消息批量扫描与按风险排序

## 适用场景

- 收到来路不明的土耳其语短信/邮件，粘贴进来核验风险
- 家里老人遇到可疑电话录音，转写并定位风险片段
- 企业在无网络环境下解析可疑链接而不实际打开
- 按行动清单向 USOM/SİBERAY 等渠道举报并生成家庭警示文本

## 场景标签

`RAG` `网络安全` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L3:  Şüpheli SMS, e-posta, bağlantı, ekran görüntüsü ve arama kayıtlarını inceleyip riskli parçaları tek tek işaretleyen
> L16: **İncele.** Bir SMS'i, e-postayı ya da bağlantıyı yapıştır; en çok dört ekran görüntüsü (PNG, JPEG, WebP), bir PDF 
> L77: Karar dil modelinin anlatısına bırakılmaz. Risk kararı `clef`'in sınırlı ve doğrulanan cevaplarından gelir; yerel b

## 星数曲线

```mermaid
xychart-beta
    title "gorkemio/siper 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-02 4 → 2026-12-08 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `61f115498e31` · [字段定义](../../DATASET.md)*
