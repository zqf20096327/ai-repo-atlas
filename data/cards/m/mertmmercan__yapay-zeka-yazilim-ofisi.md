# mertmmercan/yapay-zeka-yazilim-ofisi

⭐ 3 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/mertmmercan/yapay-zeka-yazilim-ofisi) · 个人维护

**本地运行的 3D 办公室风格多 agent 软件团队，人审批后发布 GitHub**

在用户本机运行的多 agent 应用，以 3D 办公室界面呈现一家 AI 软件公司：总经理拆分并分发工单，软件/测试/网络安全/发布四个部门各占一间房间执行任务，每步产生本地 commit。关键机制是人审工作流：计划、修复、发布均需用户确认；发布前扫描 API 密钥等敏感文件，AI 员工被禁止执行 git push/commit 等命令。依赖用户自有 Claude Code 订阅，不经付费 API；任务串行执行并消耗订阅额度。需 Node.js 20+，git clone 后 npm start 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D 办公室界面，各部门分房间工作并显示员工活动
- 计划/发布等人审关卡与可撤销的拒绝操作
- AI 员工禁用 git push/commit/gh 等命令，文件工具限项目目录
- 发布前扫描密钥/token 并阻止含敏感文件的 commit

## 适用场景

- 用自然语言工单让本地 AI 团队开发并测试小项目
- 保留最终审批权地让 AI 生成代码并发布到 GitHub 私有仓库
- 让 AI 测试与安全部门检查代码并通过浏览器截图核验界面

## 场景标签

`多智能体` `编码 Agent` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: Kendi bilgisayarında çalışan, 3D ofis görünümlü bir yapay zeka yazılım ekibi. İş emrini sen yazarsın, **Genel Müdür*
> L30: Sen: iş emri  ──►  Genel Müdür planlar  ──►  ✋ SENİN ONAYIN  ──►  Yazılım → Test → Güvenlik (her adım yerel commit)
> L53: - Ortamdaki API anahtarları agent'lara geçmez. Ofis Claude aboneliğinle çalışır, ücretli API kullanmaz.

## 星数曲线

```mermaid
xychart-beta
    title "mertmmercan/yapay-zeka-yazilim-ofisi 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `c4348918f077` · [字段定义](../../DATASET.md)*
