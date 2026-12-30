# bendanxiaogou520/antigravity-kit

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/bendanxiaogou520/antigravity-kit) · 个人维护 · 中文 README

**Antigravity 生命周期钩子自动化套件：记忆守卫与提示音**

面向 Antigravity 编码代理环境的零依赖钩子脚本集：SessionStart 清理过期日志并体检漏记的 Git 改动，Stop 阶段在大改动未写记忆时拦截提醒；提问与回合结束时后台播放提示音；另有 PowerShell 中文标题维护脚本与无窗口 Git 自动备份监视器（支持代理检测）。安装脚本自动合并 hooks.json 并保留原有钩子，全部钩子 fail-open，异常时返回退出码 0。仅支持 Windows，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SessionStart 自动清理 >7 天旧日志并体检漏记 Git 改动
- 提问/完成提示音（零阻塞、2 秒防连响、文件静音开关）
- PreInvocation 钩子在长对话压缩后自动补回关键文件上下文
- 静默 120 秒 Git 自动提交并随代理补推

## 适用场景

- 挂机等代理干活时用提示音避免错过提问与回合结束
- 防止代理记忆漏记与日志超限截断
- 长对话被压缩后自动恢复关键上下文
- 代码改动后自动后台提交推送备份

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Antigravity 原生生命周期钩子与零依赖自动化增强套件
> L43: - 自动复制 `memory_guard.py` 与 `sound_notify.py` 到 `~/.gemini/config/hooks/`，并安全合并到 `~/.gemini/config/hooks.json`（完整保留你

## 星数曲线

```mermaid
xychart-beta
    title "bendanxiaogou520/antigravity-kit 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c91510e0b925` · [字段定义](../../DATASET.md)*
