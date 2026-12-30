# cpeoples/ai-watermark-detector

⭐ 14 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cpeoples/ai-watermark-detector) · 个人维护

**检测文本/文件中 AI 水印与 C2PA 来源的研究工具（Rust CLI）**

单个 Rust 二进制的命令行检测工具：对文本按六种统计水印方案（kgw/synthid/exp/unigram/sweet/exp-edit）打分，对 jpg/png/mp4/wav/pdf 做 C2PA 签名来源核验（TRUSTED/UNTRUSTED/TAMPERED），另可扫描 git 历史中的 AI 编码代理标记。检测器与官方参考实现逐位对齐，Python 工具仅供贡献者验证正确性。README 明确限制：无厂商私钥时无法从纯文本判定 ChatGPT/Claude/Gemini 输出是否为 AI；短文本（约 100 词以下）不可靠。安装需先装 Rust 后 cargo build。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种文本水印方案与官方论文实现逐位对齐（bit-for-bit）
- C2PA 法证级文件来源核验，校验签名证书与信任列表
- score/check/scan/commits 四个子命令，支持 JSON/XML/YAML 输出
- 单二进制离线运行，无 Python/pip 依赖

## 适用场景

- 对自己持有密钥的水印文本做精确检测与研究验证
- 核验图片/视频/音频/PDF 的 C2PA 内容来源与是否被篡改
- 扫描代码仓库提交历史中的 AI 编码代理痕迹

## 场景标签

 · 领域:内容安全/数字取证

## 证据(README 行号)

> L12: Checks whether a piece of **text** or a **file** (image / video / audio / PDF) carries one
> L87: |This tool's role|Research reproduction of the *mechanism*|A **real, forensic** check on real files|
> L106: |`score`|Scores token IDs against a text watermark (kgw/synthid/exp/unigram/sweet/exp-edit)|Yes (the vendor's, or 

## 星数曲线

```mermaid
xychart-beta
    title "cpeoples/ai-watermark-detector 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-30"]
    y-axis "stars" 10 --> 15
    line [11, 12, 14, 14]
```

2026-12-01 11 → 2026-12-30 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a7bdb1d437cc` · [字段定义](../../DATASET.md)*
