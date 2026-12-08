# expl01t-search/exteragram-plugin-skill

⭐ 5 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/expl01t-search/exteragram-plugin-skill) · [官网](https://plugins.exteragram.app/docs) · 个人维护

**帮 AI 编码代理编写/修复/打包 exteraGram 插件的技能包**

供 AI 编码代理使用的技能（skill）资料包，内容源自 exteraGram 官方文档与 SDK stubs：17 个参考文档、40 个 Telegram 关键类的字段/方法索引、11 条硬性规则与分场景工作流，指导代理完成插件编写、修复、性能调整、SDK 迁移、.elyx 打包与发布。附 Python 脚本：静态检查器 check_plugin.py、Elyx 构建器、仓库索引生成器、ADB dev-server 客户端。脚本在 Python 3.10+ 运行且无必需依赖；插件只能在手机应用内运行，代理仅做静态检查。非官方，与 exteraSquad 无关联，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个参考文档与 40 个 Telegram 类的索引（基于 exteraGram 13.2.2 源码生成）
- check_plugin.py 静态检查器：未注册钩子、缺失 HookResult、阻塞调用、int32 字面量等
- build_elyx.py 打包 .elyx 并在构建前运行检查器
- 支持 14+ 种代理/编辑器的安装目标与统一 .md 单文件分发

## 适用场景

- 让 Claude Code/Codex/Cursor 等代理从零编写 exteraGram 插件
- 把旧 .plugin 迁移到 SDK 1.4.6.5 并打包为 Elyx
- 打包发布前用静态检查器排查插件错误

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: на GitHub. Скилл даёт ему документацию SDK, правила, шаблоны и проверку кода,
> L149:     S --> R[(17 справочников<br/>+ индексы 41 класса)]
> L242: The skill has 17 references distilled from the official docs and the SDK stubs, plus field and method indexes of 4

## 星数曲线

```mermaid
xychart-beta
    title "expl01t-search/exteragram-plugin-skill 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-04 4 → 2026-12-08 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `83bd57d89112` · [字段定义](../../DATASET.md)*
