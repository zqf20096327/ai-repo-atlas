# BBsouS/agy-suite

⭐ 5 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BBsouS/agy-suite) · 个人维护

**为 Antigravity 用户提供配额/上下文观测与记忆管理插件套件**

面向 Antigravity 编辑器用户的三个独立静态插件套件，零外部依赖，通过 `~/.gemini/config/plugins/` 安装。包含 HUD 侧边栏（模型压缩估算仪表盘、KV 缓存命中率、5小时/每周配额仪表盘）、Core（/doctor 环境诊断、/cleanup 会话归档、/rc 基于 transcript.jsonl 的 0-token 上下文恢复）以及可选的 sync（双层记忆 MEMORY.md + 异步 Git 同步）。开发者使用 Node.js 内置模块构建；提供 npm test 和 --dry-run 选项进行验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零依赖：仅使用 Node.js 内置模块，无 node_modules
- HUD 显示模型分组压缩估算仪表盘、KV 缓存命中率及 5h/周配额
- /rc 从本地 transcript.jsonl 中提取带有 CHECKPOINT epoch 分组的用户输入和问答，用于差异对比恢复
- 非破坏性备份 (.agy-bak-*) 和一键卸载还原

## 适用场景

- 查看剩余配额和上下文压缩估算，而无需猜测
- 通过 /rc 恢复压缩后在长会话中丢失的初始指令
- 使用 /cleanup 归档过期的会话以清理会话列表
- 使用 MEMORY.md 在多台机器上共享工作上下文

## 场景标签

`LLM 可观测性` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 반중력(Antigravity) 실사용 중 자주 겪는 **할당량·컨텍스트 불안, 잦은 재기동, 무한 멈춤, 세션 비대화, 기억 휘발**을 외부 의존성 `0개`의 정적 플러그인 3종으로 해결하는 모듈형 개선 키트
> L23: 하나의 결정론적 설치기(`install.mjs`)가 사용자의 `~/.gemini/config/plugins/`에 최대 3개의 독립 플러그인을 설치합니다. 기본 설치(`hud,core`)에서는 외부 네트워크 
> L63: 요구 사항: **Node.js `>= 18.0.0`**

## 星数曲线

```mermaid
xychart-beta
    title "BBsouS/agy-suite 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c6135e698aff` · [字段定义](../../DATASET.md)*
