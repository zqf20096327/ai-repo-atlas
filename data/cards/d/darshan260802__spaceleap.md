# darshan260802/spaceleap

⭐ 6 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/darshan260802/spaceleap) · [官网](https://spaceleap.darshanpatel.app) · 个人维护

**语音驱动的 macOS 桌面操作 agent：动口让 Mac 应用替你干活**

面向 macOS（Apple silicon）的菜单栏语音 agent：按住快捷键或说出唤醒短语后，读取屏幕、移动指针、点击与输入，在真实应用和网页中逐步执行任务，执行前会请求确认，Esc 双击可随时停止。语音在本地转文本（Apple 识别器或 GGUF 格式语音模型），回复可离线语音朗读。模型连接支持 ChatGPT 订阅登录、Claude Code、OpenAI/Anthropic 兼容地址及本地服务。安装方式为下载 .dmg 拖入 Applications。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音控制真实 Mac 应用与网页：读屏、移动指针、点击、输入，逐步可见执行
- 四种对话触发方式：Control-Space、按住右 ⌘、自定义唤醒短语、点击输入
- 本地语音识别：Apple 识别器或 Hugging Face 缓存目录中的 GGUF 转写模型
- 屏幕绘制与绘画应用协作：模型输出小程序描述，逐笔在画布上作画

## 适用场景

- 动口让 Mac 完成多步操作，如新建备忘录并添加条目
- 在屏幕上标记、圈点、为按钮编号以讲解界面
- 在绘画应用中用一句话生成草图并逐步修改
- 混合多语言语音指令控制应用与搜索

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Say what you need, and Spaceleap does it in your Mac's apps while you watch.
> L14: Press **Control-Space** and talk, hold **right ⌘**, or say **"Hey buddy"**. Spaceleap reads your screen, moves the 
> L126: Spaceleap needs a model that can read images. Open **Settings > Model** and pick a connection:

## 星数曲线

```mermaid
xychart-beta
    title "darshan260802/spaceleap 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-31 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9c424cf26359` · [字段定义](../../DATASET.md)*
