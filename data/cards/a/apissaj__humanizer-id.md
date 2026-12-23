# apissaj/humanizer-id

⭐ 300 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/apissaj/humanizer-id) · 个人维护

**面向 AI agent 的印尼语学术文本编辑规则库**

供 AI agent 每次编辑会话读取的印尼语学术与专业文本编辑规则集：包含 790 条带官方文献页码出处的规范性规则，按 1 个父级 SKILL.md 加 14 个子技能（五个层级、九个领域）分层加载以节省上下文。规则针对机器翻译腔、嵌套名词化、轻动词、句子碎片化等 LLM 输出特征，提供 During（边写边改）与 After（事后编号审计）两种模式，附带基于 Python 标准库的确定性审计 CLI。声明不含数据造假，且明确不是 AI 检测器绕过工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 790 条规则均标注官方文档出处与页码
- 父级+14 个子技能按需分层加载，节省 agent 上下文
- 纯标准库的确定性审计 CLI，输出编号审计报告
- 提供 18 个高校论文格式的预设（ui/itb/ugm 等）

## 适用场景

- 用 Claude Code 等 coding agent 编辑印尼语论文初稿
- 对已有印尼语稿件做编号审计后再逐条确认修改
- 按所在高校的论文格式规范（如 UGM/ITB 预设）修改毕业论文
- 将 PROMPT.md 粘贴到 ChatGPT/Claude 自定义指令中编辑文本

## 场景标签

`提示工程` `AI 写作` `编码 Agent` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Humanizer ID** adalah buku aturan yang dibaca agen AI setiap sesi penyuntingan naskah Indonesia. Ia membersihkan 
> L44: Sejak v2.1.0 panduan editorial dipecah agar hemat konteks agen: induk dimuat dulu, sub-kaidah hanya yang relevan de
> L119: Bila paket Python sudah terpasang, satu perintah memasang skill ke semua agen AI terdeteksi (Hermes Agent, Claude 

## 星数曲线

```mermaid
xychart-beta
    title "apissaj/humanizer-id 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 245 --> 305
    line [250, 251, 256, 260, 261, 262, 264, 266, 268, 271, 277, 281, 282, 284, 285, 288, 290, 293, 296, 300, 300]
```

2026-11-24 250 → 2026-12-23 300（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ef610278ae60` · [字段定义](../../DATASET.md)*
