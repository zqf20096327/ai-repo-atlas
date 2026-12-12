# edtpui/essayharness

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/edtpui/essayharness) · 个人维护

**为申请者从本地经历库起草有依据的文书**

一个本地优先的桌面/自托管应用：用户先口述（本地 Whisper 转录）或导入文件，形成纯文件存储的经历库；收到文书题目后，agent 依据经历库提出 2-3 个切入角度、提出缺口问题补充细节，并仅基于用户素材起草、修改与事实核查，每个版本保留。支持多问题申请在同一聊天中协同处理，内置故事关系图谱。数据存于单一本地文件夹；写作模型自带 API key 或经 Ollama 完全本地运行。AGPL-3.0 许可，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经历库 + 缺口提问的起草机制，只基于用户素材生成并做事实核查
- 内置本地 Whisper 语音转录，音频不出本机
- 25+ 模型提供商接入及任意 OpenAI 兼容端点（含 Ollama 本地模型）
- 经历/文书关联的故事图谱可视化

## 适用场景

- 起草 Common App 与奖学金申请文书
- 准备社团职位、研究项目、求职书面问答
- 把同一段经历复用到多份申请材料中

## 场景标签

`AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: Dictate your life experiences once and keep them in a local **experience bank**. When a prompt lands, a Common App 
> L27: - **Local first.** Everything is plain files in one folder on your machine. Bring your own model key, or run fully 
> L40: 3. **Essays.** Paste the prompt, the length limit and the criteria, then work on the essay in a **chat**: tell it s

## 星数曲线

```mermaid
xychart-beta
    title "edtpui/essayharness 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4d262319fe82` · [字段定义](../../DATASET.md)*
