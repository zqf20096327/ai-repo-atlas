# markai-Studio/markai-os

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/markai-Studio/markai-os) · [官网](https://markaistudio.com/markai-os) · 组织维护

**语音控制的 Linux 发行版：说话即操作电脑**

基于 Kubuntu 的开源 Linux 发行版，核心是语音代理：语音对话（含离线）、一句话执行多项任务、按例程自动运行、重要操作前征求确认。安全机制以代码实现：所有操作经 decidir() 分级控制（自由/需确认/一次性代码/禁止/终端管控），外部读取内容不作为指令。ISO 约 4.8 GB，支持 UEFI 64 位 PC，可先 live 试用或与 Windows 并存安装，支持英语/西语/意语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音对话与语音识别，支持离线使用
- 代码级安全刹车：decidir() 五级操作管控
- 例程学习：定时摘要、工作模式等自动执行
- 可选接入免费 Groq 或 Gemini 账户加速回答

## 适用场景

- 用语音完成设置闹钟、加购物清单等日常操作
- 让安装软件等敏感操作前强制人工确认
- 在老旧 UEFI 笔记本上运行轻量语音代理系统

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  A free, open-source Linux distro based on Kubuntu, with a voice agent at its core. Its safety brakes live in code, 
> L32: The AI only proposes. Every action goes through `decidir()` in `v3/nucleo/frenos.py` before anything is touched. Le

## 星数曲线

```mermaid
xychart-beta
    title "markai-Studio/markai-os 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c2052e6d40c3` · [字段定义](../../DATASET.md)*
