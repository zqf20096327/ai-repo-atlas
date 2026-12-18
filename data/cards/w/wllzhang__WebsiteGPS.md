# wllzhang/WebsiteGPS

⭐ 3 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/wllzhang/WebsiteGPS) · [官网](https://github.com/wllzhang/WebsiteGPS#readme) · 个人维护 · 中文 README

**为编码 Agent 提供中文网站 DOM 避坑地图与零依赖定位器库**

以仓库形式提供四类可直接复用的组件：`sites/` 站点避坑手册与 JSON Schema 校验的定位器地图、单文件浏览器内 DOM 引擎 `dom_radar.js`（穿透 Shadow DOM/iframe、本地指纹自愈）、只读环境探针、拟人化输入规划器。面向需要针对中文创作者后台等复杂站点编写自动化脚本的开发者与编码 Agent，Agent 安装为 skill 后可查阅手册，日常运行阶段脚本直跑、不经大模型、零 Token。零运行时依赖，需 Node >= 20。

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

- 18 个根域名 / 45 项能力的定位器地图，34 项经真实浏览器回放验证
- 单文件 DOM 引擎支持多层 Shadow DOM 穿透、指纹自愈、只读瞄准与零残留卸载
- Agent Skill 形式安装，支持 Claude Code/Codex/Cursor 等 7 类编码 Agent
- Fail-Closed 脱敏扫描，自动阻断凭据、API Key、手机号等敏感内容

## 适用场景

- 针对中文创作者后台写/修自动化脚本时查阅避坑手册与定位器
- 在高频重复的发稿、签约、数据巡检业务中直跑确定性 CLI
- 为浏览器自动化脚本注入 Shadow DOM 定位与拟人化输入能力

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: - **开发 / 修脚本阶段（AI 辅助）**：当你要针对复杂网站（尤其是中文创作者后台）写或修自动化脚本时，让编码 Agent 查阅这里的 `GUIDE.md` 避坑手册和 `sites/` 定位器，直接复用 `core/dom
> L33: 1. **`sites/` 站点避坑手册与定位器地图（三件套）**

## 星数曲线

```mermaid
xychart-beta
    title "wllzhang/WebsiteGPS 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3126625e9ca1` · [字段定义](../../DATASET.md)*
