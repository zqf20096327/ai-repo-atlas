# yaoyouzhong/boss-resume-filter

⭐ 25 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/yaoyouzhong/boss-resume-filter) · [官网](https://yaoyouzhong.github.io/boss-resume-filter/) · 个人维护 · 中文 README

**面向招聘团队的本地优先 AI 简历筛选桌面工具**

桌面应用覆盖招聘流程五个环节：配置岗位、获取候选人（BOSS 直聘自动读取或批量导入 PDF/DOCX/DOC/TXT/MD/RTF/HTML）、规则评分初筛、复核联系、跟进复盘。筛选以硬条件与技能权重的可解释规则分为基础，AI（API 服务或 Codex 本机订阅）仅作可选辅助，证据不足或冲突时转人工复核。数据默认保存在本机，API Key 存入 Windows DPAPI 或 macOS Keychain。普通用户直接下载安装包运行，无需安装 Python；开发调试可源码运行。README 声明其非 BOSS 直聘官方工具，浏览器自动化可能触发平台风控。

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

- BOSS 直聘推荐候选人自动滚动读取与筛选
- 规则分保留拆解与关键词证据，推荐等级 75–100/65–74/55–64 三档
- 支持 API 服务与 Codex 本机订阅两种 AI 接入方式，可测试连接与图片能力
- 独立学历与学位证书核验助手（Windows 与 Apple Silicon macOS）

## 适用场景

- 从 BOSS 直聘推荐列表中按岗位要求批量初筛候选人
- 批量导入猎头、内推等外部 PDF/Word 简历做统一评分复核
- 对简历附带的学历学位证书图片进行识别与学信网核验
- 招聘团队按岗位记录反馈并复盘筛选效果

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: |**AI 辅助判断**|可选增强岗位解析、候选人画像和简历评估；AI 只提供辅助证据，冲突或信息不足时进入人工复核|
> L67: **导入本地简历**：在「岗位配置」新建并保存岗位，再从首页「常用工作 → 导入外部候选人」选择简历并指定岗位。只做规则筛选时，无需连接 Chrome、登录 BOSS 直聘或配置 AI。可以先完成合成简历试筛。
> L5: **面向招聘团队的开源 AI 简历筛选工具，支持 Windows 和 macOS。** 筛选 BOSS 直聘推荐候选人，或批量导入 PDF、Word 等简历。通过岗位规则初筛，按需使用 AI 辅助评估，再由招聘人员复核。数据默认保存

## 星数曲线

```mermaid
xychart-beta
    title "yaoyouzhong/boss-resume-filter 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-24 24 → 2026-12-23 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5a98f0a183d5` · [字段定义](../../DATASET.md)*
