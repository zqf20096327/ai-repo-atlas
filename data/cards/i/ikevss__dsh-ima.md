# ikevss/dsh-ima

⭐ 17 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ikevss/dsh-ima) · [官网](https://www.npmjs.com/package/ik-dsh-ima) · 个人维护 · 中文 README

**把腾讯 ima 知识库接入 DeepSeek Harness 的插件：agent 可搜可读写**

DeepSeek Harness 插件：侧边栏浏览腾讯 ima 知识库（个人/共享分组、文件夹层级、面板内预览 PDF/Office/图片/音视频等格式），顶部搜索框跨全部知识库按正文检索并高亮命中处。宿主半注册 7 个 agent 工具（5 读 2 写），每轮对话把库清单注入模型上下文使 agent 主动检索；v1.10 起支持上传 23 种格式文件与收录网页/微信文章，走 ima 官方 OpenAPI。仅访问 ima.qq.com 一个外部域名，无安装期脚本与遥测。已知边界：单页库列表上限 20、上传约 30MB、订阅知识库不可读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 agent 工具：按正文搜索、列库、读文件正文，及上传文件/收录网页两个写工具
- 每轮对话自动注入知识库清单到模型上下文
- 面板内预览 PDF/Word/Excel/PPT/音视频/Markdown 等，预览引擎按需加载
- 一键绑定 ima 账号，无 Chrome/Edge 时降级为手动填写

## 适用场景

- 在 DSH 对话中让 agent 直接检索自己 ima 里的资料
- 拖拽文件或贴链接把网页文章收录进 ima 知识库
- 侧边栏集中浏览与预览 ima 中的文档、笔记、会议记录

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: > 把腾讯 ima 的知识库接进 DeepSeek Harness：侧边栏浏览知识库，**agent 能自动检索、读取，也能往里写**。
> L41: |Agent 工具|7 个工具：5 个读 + 2 个写（`ima_upload_file` / `ima_add_url`）|
> L288: 插件注册 5 个工具，模型按需调用：

## 星数曲线

```mermaid
xychart-beta
    title "ikevss/dsh-ima 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 12 --> 18
    line [13, 15, 14, 15, 17, 17]
```

2026-12-03 13 → 2027-01-02 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9691aad70145` · [字段定义](../../DATASET.md)*
