# tolgabuyuktanir/Mehteran

⭐ 11 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tolgabuyuktanir/Mehteran) · [官网](https://tolgabuyuktanir.github.io/Mehteran/) · 个人维护

**在本地编排已有 AI 订阅工具执行文档处理工作流的应用**

Mehteran 把重复的 AI 作业固化为可复用的工作流：读取 PDF/Word/网页/扫描件/录音，交给用户已有的 AI 账号（Claude Code、Codex CLI、Antigravity CLI、本地模型）处理，再由第二个模型核对答案并等待人工批准，最后输出 Word/PDF/HTML 等格式。内置 78 个模板工作流，支持一句话生成或修改工作流、最多 50 个文件并行读取、定时与命令行运行、18 种界面语言。本机不另设账号与服务器，文本仅发送到用户选定的 AI 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作流含 Read/Ask/Loop/Check/Branch/Approve/Save 七类步骤，依赖无关步骤并行执行
- 用第二个模型核对答案与出处，重要步骤等待用户批准
- 复用已有订阅或本地免费模型，移除 API key 计费路径
- 界面 18 种语言，定时/批量运行默认仅限本地模型

## 适用场景

- 三篇文献并行读取后做综述并用另一模型核对引用
- 批量解释合同或生成会议纪要并输出 Word 文件
- 用本地模型离线处理不想外发的文档

## 场景标签

`工作流自动化` `科研工具` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Your AI workflows, on your computer. Read: PDF, Word, web, scans. Ask: Claude, Codex, Gemini, local. Check: a secon
> L26: **Mehteran runs your AI jobs for you, the same way every time.**
> L51: |✦|**Ask**|sends that text with an instruction, and gets the answer|an AI model that you choose|

## 星数曲线

```mermaid
xychart-beta
    title "tolgabuyuktanir/Mehteran 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 12
    line [6, 7, 8, 9, 10, 11, 11]
```

2026-11-30 6 → 2027-01-02 11（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1c8e2c200aaf` · [字段定义](../../DATASET.md)*
