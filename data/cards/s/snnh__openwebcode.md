# snnh/openwebcode

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/snnh/openwebcode) · 个人维护 · 中文 README

**自托管浏览器 AI 编码工作台，优化国产模型编程体验**

自托管的 AI 编码工作台，部署在存放代码的机器上，通过浏览器让 Agent 在真实仓库里定位问题、修改文件并运行测试。任务在服务端执行，关浏览器不中断。机制上提供 ask/acceptEdits/review/yolo 四级权限、bubblewrap/AppContainer 沙盒、发送消息前的自动检查点与文件/会话回滚（btrfs/ZFS/overlayfs/ReFS 或 git-shadow）。原生支持四类模型协议，另可接入 DeepSeek、Qwen、Ollama 等兼容端点；提供 Headless CLI 与 MCP/扩展配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端执行任务，支持远程访问与手机审批
- 四级权限模型与 bubblewrap/AppContainer/Landlock 沙盒
- 自动检查点快照，支持文件级或完整会话回滚
- 提供 owc run Headless CLI（NDJSON 事件输出、--read-only、退出码约定）

## 适用场景

- 让 Agent 在本地或服务器仓库里定位并修复问题、补测试
- 长任务后台跑，用手机远程跟进进度和审批操作
- 接入 DeepSeek/Qwen 等模型做代码工作台
- 查看 Token 分布和 USD/CNY 费用估算以控制上下文花费

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  自托管的 AI 编码工作台，在浏览器里读代码、跑测试、审查改动。
> L18: 把 OpenWebCode 装在存放代码的电脑或服务器上，接入你选择的模型，就能让 Agent 在真实仓库里定位问题、修改文件并运行测试。
> L92: 原生支持 **Anthropic Messages、OpenAI Chat Completions、OpenAI Responses** 和 **Google Gemini `generateContent`**，另支持决策模型端

## 星数曲线

```mermaid
xychart-beta
    title "snnh/openwebcode 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `466c2a1b65b4` · [字段定义](../../DATASET.md)*
