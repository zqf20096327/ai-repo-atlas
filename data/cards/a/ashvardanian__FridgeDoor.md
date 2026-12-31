# ashvardanian/FridgeDoor

⭐ 59 · Rust · 推送 2026-12-25 · [GitHub](https://github.com/ashvardanian/FridgeDoor) · [官网](https://usearch-images.com) · 个人维护

**家庭照片库：用本地多模态模型做自然语言语义搜图**

面向家庭的本地照片库服务：指向本地照片文件夹后，全家可在浏览器（电视、桌面甚至智能冰箱）浏览检索。核心机制是用 UForm 多模态模型将照片与查询短语转为向量，USearch 做近邻检索，可选接 llama.cpp 运行的语言模型解析问题中的地点、距离与日期并过滤。照片只读不上传、无云账号、无独立数据库。提供 Docker 启动与 Rust/Node.js 源码构建两种方式；不支持 raw 文件与视频，不能按人名检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UForm 多模态向量检索：'birthday cake' 类查询无需标签或相册
- 可选 llama.cpp 语言模型拆解问题中的地点、距离与日期
- 多语言提问：小型本地语言模型支持非英语或口语化问题
- 同一进程集成 UForm/USearch/UStore/UCall/StringZilla/ForkUnion 六个库

## 适用场景

- 把全家的照片文件夹集中到一个可搜索的本地图库
- 用'去年冬天在佛蒙特拍的狗'这类口语化描述找照片
- 家庭局域网内多设备（含电视）浏览照片
- 跨文件夹检测重复存储的照片

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: __FridgeDoor__ is a photo library for your home.
> L46: - UForm, in C++, turns photos and phrases into comparable vectors.
> L90: To read questions with a language model, run one with llama.cpp and name its address with `--reader`:

## 星数曲线

```mermaid
xychart-beta
    title "ashvardanian/FridgeDoor 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-25 58 → 2026-12-31 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dfa3c0d4aaa9` · [字段定义](../../DATASET.md)*
