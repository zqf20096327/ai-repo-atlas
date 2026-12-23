# saita-kun/saita-kun-planner

⭐ 10 · Shell · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/saita-kun/saita-kun-planner) · [官网](https://www.subsidy-support.tech) · 个人维护

**中小企業者がClaude Codeで補助金申請用事業計画書の叩き台を作るOSSテンプレート**

Apache-2.0のGitHubテンプレートrepoで、Claude Code契約者が公式公募要領（PDF等）を読み込ませ、その制度の要件・提出物・締切に合わせて質問・叩き台作成・機械検証を進める作業環境。slash commands（/setup→/ingest-guidelines→/draft-section→/verify→/finalize等）とシェルチェッカー（tools/check-spec.sh等）を同梱し、字数・必須セクション・[要確認]箇所を検証。申請代行ではなく、作成主体は申請者本人。利用にはClaude Code契約環境が必要で、動作確認済み環境はmacOS/Linux（WindowsはWSL推奨）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 公募要領を読み込んで制度ごとに要件・検査が切り替わる構造化specフロー
- 字数・必須セクション・coverage gapsを検証するシェルチェッカー同梱
- 十数個のClaude Code slash commandsで工程を段階管理（progress.html出力）
- 小規模事業者持続化補助金の読み取り済みspecを同梱

## 适用场景

- 補助金申請用の事業計画書の叩き台を自分で作りたい
- 公募要領の要件と自社情報の突き合わせを整理したい
- 提出前の字数・必須項目の抜けを機械で確認したい

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L11: saita-kun-planner とは、中小企業・個人事業主が自分の Claude Code で補助金申請用の事業計画書の叩き台を作るための、無料 OSS（Apache-2.0）の GitHub テンプレート repo である。
> L15: **補助金の種類を問わず使えます。** 同梱データの無い制度で確かめた範囲は実走で確かめた範囲にあります。申請したい制度の公式の公募要領（PDF など）を読み込ませると、その制度の要件・提出物・締切に合わせて、質問・叩き台づくり・
> L64: - 事業計画書を spec の 1 セクションずつ、補助金審査で見られる「課題、解決策、実現性、効果、数値根拠」の流れで叩き台化できます。

## 星数曲线

```mermaid
xychart-beta
    title "saita-kun/saita-kun-planner 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fe30634f8cff` · [字段定义](../../DATASET.md)*
