# hyperbluer/hyperman

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/hyperbluer/hyperman) · [官网](https://www.hyperman.space) · 个人维护 · 中文 README

**本地优先的个人 AI 工作台：整合助手、笔记、理财与辅导**

基于 Tauri v2 + FastAPI 的桌面端个人工作台，将待办执行、多模型 AI 对话治理、本地编码 Agent 编排、Obsidian 笔记同步、多品类投资行情、K12 学习辅导与多币种账本整合在同一本地闭环中。数据存于本机 SQLite 并可选同步 Obsidian；提供桌面安装包、Docker 自托管与源码三种获取方式，支持 iOS/Android PWA 与微信远程交互。K12 辅导与投研等模块依赖用户自行配置大模型 API Key，未配置时降级为本地逻辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预置六大厂商 API 并支持 Ollama/LM Studio 等自定义端点，含故障切换与场景路由
- 统一纳管 agy/codex/codebuddy/opencode 四个编码 CLI，高危指令远程审批
- 数据本机 SQLite 存储，API Key 物理隔离于 0600 权限文件
- 离线 Vision OCR 与 A4 练习卷 PDF 生成

## 适用场景

- 在单一桌面空间管理待办、笔记、账本与投研跟踪
- 统一管理多家大模型 API 并监控 Token 用量与预算
- 通过手机或微信远程查看晨报、收件与审批编码 Agent 指令
- 为孩子生成结构化练习卷并维护错题本

## 场景标签

`AI 助手` `知识库管理` `金融量化` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L5: **本地优先的 AI 个人工作台 · 桌面端指挥舱 + 移动伴侣端 + 7×24 本机守护中枢**
> L28: 多数效率工具把你的工作流切碎在十几个孤立的 App 和云端 SaaS 里。**Hyperman** 采用 **「桌面端做重（指挥舱）+ 手机端做轻（遥控器）+ 7×24 本机守护中枢」** 的一体化架构，将日常执行、AI 多模型治
> L30: - **本地优先，数据完全归你**：结构化状态存于本机 `SQLite (WAL + FTS5)`，长文知识双向同步至你的 **Obsidian Vault**（标准 Markdown，零锁定）；亦支持一键 **Docker 云端

## 星数曲线

```mermaid
xychart-beta
    title "hyperbluer/hyperman 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-14 5 → 2026-12-19 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `67c0681df297` · [字段定义](../../DATASET.md)*
