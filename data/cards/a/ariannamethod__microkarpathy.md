# ariannamethod/microkarpathy

⭐ 14 · HTML · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ariannamethod/microkarpathy) · [官网](https://x.com/@olegataeff) · 组织维护

**无权重无依赖的 Python 教育脚本：对提示词做词级解剖与重组**

单文件 Python 脚本，无依赖、无网络、无自回归生成：输入提示词后去除停用词与标点，按长度/稀有度/位置选核心词，用 FNV-1a 哈希嵌入与余弦相似度递归生成词义突变树，再经 Dario Equation（含未训练的 ghost transformer、bigram 亲和、Hebbian 痕迹、Kuramoto 振荡器调制温度）重组文本，末尾输出押韵双行 CODA。可读取任意文本文件作为词表，浏览器页面支持点击突变词回溯到原书句子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无依赖、无网络、无训练权重，首词会话确定性（seed 42）
- hash-embedding 余弦相似度驱动递归词义突变树
- 任意语言文本文件可直接充当词表（一行一词元）
- 浏览器页面可点击片段回溯至原书具体位置

## 适用场景

- 教学演示提示词如何被逐步分解与变异
- 用任意语言的文本文件构建词级或句级突变图谱
- 在浏览器中交互式探索重组文本与原书的对应关系

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: ´microKarpathy' is an atomic Python scrypt which takes (for educational purposes) your innocent prompts, tears them 
> L69: the ghost transformer is real — same architecture as Karpathy's microgpt (multi-head attention, RMSNorm, FFN). but 

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/microkarpathy 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `35a36805b416` · [字段定义](../../DATASET.md)*
