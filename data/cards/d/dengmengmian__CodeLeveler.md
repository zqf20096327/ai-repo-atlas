# dengmengmian/CodeLeveler

⭐ 162 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/dengmengmian/CodeLeveler) · 个人维护 · 中文 README

**在本地仓库工作的编码 agent CLI，改动可审查**

以 Rust 编写的本地优先编码 agent：读取代码、编辑文件并在本地工作区运行测试，用户可在终端 UI 中检查工具输出与 diff，会话可恢复（resume），也可通过 CLI 直接执行任务。模型负责语义理解与执行决策，harness 提供权限、安全、持久化环境；权限分 Auto/Restricted/Full 三档，会话记录留在本地。提供安装脚本、Homebrew 与 Windows 压缩包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取代码、编辑文件、运行测试，改动以 diff 形式可审查
- 终端交互 UI、CLI 单任务运行与会话恢复三种入口
- 三级权限模式（Auto/Restricted/Full），Linux 用 bubblewrap 限制命令
- 支持 OpenAI 兼容接口的多个模型提供商配置

## 适用场景

- 让 agent 在本地项目中查找并修复失败的测试
- 交互式检查每一步工具输出与文件改动后再合入
- 从脚本中直接运行带验收标准的编码任务
- 断点续作：之后重新打开上一个会话继续工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A coding agent that works in your local repository
> L8: CodeLeveler reads code, edits files, and runs tests in your local workspace. Inspect tool output and diffs in the te

## 星数曲线

```mermaid
xychart-beta
    title "dengmengmian/CodeLeveler 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-27", "2026-12-05"]
    y-axis "stars" 7 --> 177
    line [104, 21, 162, 163, 162, 162]
```

2026-11-02 104 → 2026-12-05 162（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `15dd25aa9ed1` · [字段定义](../../DATASET.md)*
