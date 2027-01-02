# OthmaneBlial/FreeComputerUse

⭐ 85 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/OthmaneBlial/FreeComputerUse) · [官网](https://othmaneblial.github.io/FreeComputerUse/) · 个人维护

**本地浏览器任务录制回放 agent：重复任务零模型调用**

在本地机器上运行的浏览器自动化 agent：用户以演示、文字描述、保存模型运行等方式录制任务为 procedure（含命名值、成功检查、版本恢复、JSON 导入导出），页面未变化时用 Playwright 以零模型调用回放；页面变化时模型只修复该步骤并保存为新版本。发布、支付等敏感步骤每次运行需人工批准，浏览器数据留在本地。默认无 key 即可教学、回放与读取页面；需要模型计划/修复时才配置 API。可通过 MCP 从 Claude Code、Codex 或 Cursor 调用。仅 macOS+Chrome 经测试，Windows/Linux 未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务保存为 procedure，页面匹配时回放零模型调用
- 页面变化时模型仅修复失败步骤并保存版本
- 敏感步骤每次运行等待人工批准，密码不保存
- 可导出为无密钥的 Playwright 脚本

## 适用场景

- 重复发布应用、上传安装包并提交审核
- 定期下载发票等循环文档并校验文件
- 用新值反复填写同一内部表单
- 通过 MCP 让编码 agent 执行已录制的浏览器任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A browser agent you teach once. It replays the task on your machine without calling the model.
> L24: FreeComputerUse saves the task as a **procedure**: readable steps with named values.
> L51: **3. Replay it.** Playwright runs the steps on your machine, and a check at the end confirms the result.

## 星数曲线

```mermaid
xychart-beta
    title "OthmaneBlial/FreeComputerUse 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 92
    line [11, 43, 69, 70, 72, 73, 72, 74, 77, 78, 82, 85, 85]
```

2026-12-03 11 → 2027-01-02 85（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `913ee9c617fa` · [字段定义](../../DATASET.md)*
