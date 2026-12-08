# 老袍 AI 视频剪辑 Skill（`laopao-ai-video-skill` · v0.2）

> 🎬 **挑战不用 PR、AE、剪映，从 0 打造一整套全自动 AI 视频剪辑 Skill**
> 当前版本：**v0.2**（EP01 全面进化：`01-charts` 升级为**「电影级 3D 液态水晶图表三连模板 + 旁白友好型四层影院声效」**｜16:9 横屏 1080p）

---

## 一、 v0.2 核心升级：从“2D 教案图表”跃迁到“自媒体电影大片”

传统方式做一条百万大V同款 3D 电影级动态图表（影视飓风 / Apple Keynote / 小Lin说高能段质感），要开 C4D / AE 建模打光、绑三维摄像机、调材质倒影、再进 PR 找 10 条音效卡点混音，折腾半天起步。

装上 **`laopao-ai-video-skill` v0.2** 后，你只需要把数据丢给 AI，发一句大白话：
> *“用老袍AI视频剪辑skill，把这组数据做成 8.5 秒 16:9 电影级 3D 飞行折线图，重点在 2024 拐点点火变色，配旁白友好型影院声效并导出 MP4。”*

AI 会自动调用内置的**三套 3D 电影模板（柱状图 / 饼图 / 穿梭折线图）+ 冰火液态水晶材质 + 黑曜石镜面倒影 + 4 总线旁白友好型实录音效**，自动过完布局/对比度/响度双质检，一键输出可直接拖进剪映/PR 垫在口播下的 1080p MP4！

---

## 二、 1 分钟安装速查表（防劝退指南）

### 情况 A：我是纯小白（只用网页版 DeepSeek / Claude / ChatGPT / Gemini）
不需要装任何软件！直接打开同目录下的 **[`小白版_直接复制提示词.md`](./小白版_直接复制提示词.md)**，任选**3D 柱状图 / 3D 饼图 / 3D 飞行折线图**提示词并替换你的数据，发给网页版 AI 即可直接预览大片级 3D 动画。

### 情况 B：我用 AI Agent / 编程工具（强烈推荐，自动渲染 1080p MP4 + 电影声效）

| 你使用的工具 | 安装方式 / 存放路径 | 备注 |
| :--- | :--- | :--- |
| **WorkBuddy（腾讯）** | ① 左侧 **「专家·技能·连接器」→「添加/上传技能」**，上传本仓库压缩包 `.zip` 或从 Git 链接导入；<br>② 或手动解压到 `~/.workbuddy/skills/laopao-ai-video-skill/`（Windows：`C:\Users\你的用户名\.workbuddy\skills\laopao-ai-video-skill\`） | 启用并新建会话后，直接说“用 `laopao-ai-video-skill` 做图表” |
| **Antigravity** | `~/.gemini/config/skills/laopao-ai-video-skill/` 或项目 `.agents/skills/` | 放进去后直接对话调用 |
| **Claude Code** | `~/.claude/skills/laopao-ai-video-skill/` 或项目 `.claude/skills/` | 支持直接联动本地 HyperFrames 渲染 |
| **Cursor** | 项目 `.cursor/skills/laopao-ai-video-skill/` | Agent 模式自动读取 `SKILL.md` |
| **Codex** | `~/.codex/skills/laopao-ai-video-skill/` | 直接识别标准 `SKILL.md` 规范 |

> **一句话命令行安装（适用于已安装 Node.js 的用户）**：
> ```bash
> npx skills add laopao-ai/laopao-ai-video-skill
> ```
>
> **渲染引擎前提（仅自动导出 MP4 时需要）**：本机安装 Node.js（v18+）与 FFmpeg，通过 `npx hyperframes render` 一键输出 1080p MP4（AI 会自动执行完整校验与渲染）。

---

## 三、 3 句直接抄作业的测试咒语（三连模板全覆盖）

### 咒语 1：电影级 3D 液态水晶柱状图（年度暴涨对比）
> 用 `laopao-ai-video-skill` 的 `01-charts` 模块（`bar-cinema-3d-16x9` 模板），生成一条 8.5 秒 16:9 电影级 3D 柱状图视频（冰火液态水晶配色 + 旁白友好型影院声效）。数据：2021年 `$124B`、2022年 `$149B`、2023年 `$152B`、2024年 `$238B`、2025年 `$340B`、2026E `$425B`，高亮 2026E，高潮片名“全球四大科技巨头 AI 资本开支 / 5 年暴涨 3.4×”。

### 咒语 2：电影级 3D 悬浮水晶饼图（结构占比 / 资金流向）
> 用 `laopao-ai-video-skill` 的 `01-charts` 模块（`pie-cinema-3d-16x9` 模板），生成一条 8.5 秒 16:9 电影级 3D 悬浮饼图视频（旁白友好型影院声效）。数据：AI 算力芯片 `58%`（唯一主角金橙弹出）、数据中心土建 `20%`、高速网络互联 `13%`、电力与液冷 `9%`，高潮片名“AI 资本开支流向 / 算力芯片独占过半”。

### 咒语 3：电影级 3D 穿梭飞行折线图（拐点飙升趋势）
> 用 `laopao-ai-video-skill` 的 `01-charts` 模块（`line-cinema-3d-16x9` 模板），生成一条 8.5 秒 16:9 电影级 3D 穿梭飞行折线图视频（旁白友好型影院声效）。数据：2021 `$124B` → 2022 `$149B` → 2023 `$152B` → 2024 `$238B`（拐点由冰蓝实时点燃金橙）→ 2025 `$340B` → 2026E `$425B`（爆顶），高潮片名“AI 算力资本开支趋势 / 拐点飙升 3.4×”。

---

## 四、 音效授权说明与技能树路线

- 本包内置的 10 个实录音效位于 `modules/01-charts/assets/sfx/`，其中 9 个为 Pixabay / CC0 零署名商用素材，1 个主落点素材（`trailer-braam.mp3`）为 CC BY 4.0，公开商用发布时请保留 [`modules/01-charts/assets/sfx/CREDITS.md`](./modules/01-charts/assets/sfx/CREDITS.md) 中的署名。
- 完整进化记录与 EP02–EP08 路线图详见 [`CHANGELOG.md`](./CHANGELOG.md)。
