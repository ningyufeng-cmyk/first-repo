# GitHub 免费设计神器核实清单（10 个开源项目）

> 来源：抖音图文《github 上面免费设计神器。让 AI 做的设计不再有"AI 味"》
> 原帖链接：https://v.douyin.com/-76YZYwk1HY/
> 核实时间：2026-11-22；星标数、开源协议均来自 GitHub 公开接口当天返回。
>
> **先分清两类：**
> - **独立工具**：下载安装包，或打开网页就能用。
> - **AI 技能包（Agent Skill）**：本身不是软件，是给 Claude Code / Codex / Cursor 这类 AI 编程或设计助手加载的"设计规范 / 提示词包"，需要先有对应的 AI 工作台才能用，不能单独打开。

---

## 一、能直接用的独立工具

### 08 Penpot —— 开源可自部署的 Figma 平替
- 仓库：https://github.com/penpot/penpot
- 星标：约 62.6k ｜ 协议：MPL-2.0 ｜ 官网：https://penpot.app
- 用途：矢量设计、原型、团队协作，是 Figma 的开源替代。
- 上手方式：优先用官网网页版在线使用；自部署需要服务器和 Docker，新手暂不建议本机安装。
- 备注：第三方桌面端 https://github.com/author-more/penpot-desktop ，非官方。

### 09 Excalidraw —— 打开就画的手绘白板
- 仓库：https://github.com/excalidraw/excalidraw
- 星标：约 136.1k ｜ 协议：MIT ｜ 官网：https://excalidraw.com
- 用途：手绘风示意图、流程图、脑图，边讲边画，可导出图片。
- 上手方式：网页版打开即画；也提供桌面版。

### 10 Upscayl —— 免费本地 AI 放大图片
- 仓库：https://github.com/upscayl/upscayl
- 星标：约 53.0k ｜ 协议：AGPL-3.0 ｜ 官网：https://upscayl.org
- 用途：把低清图片、老图放大并尽量保清晰，本地离线处理，图片不上传。
- 上手方式：提供 Windows / Mac / Linux 安装包，适合广告素材放大、补清晰度。

---

## 二、AI 技能包（需配合 AI 编程 / 设计工作台）

### 01 open-design —— 从一句需求到可点的原型
- 仓库：https://github.com/nexu-io/open-design
- 星标：约 108.8k ｜ 协议：Apache-2.0 ｜ 官网：https://open-design.ai
- 用途：协作式 AI 设计工作台，做原型、网站、应用、大屏、演示、图片和视频。
- 备注：本身偏 AI 工作台 / 桌面应用，可独立运行，但功能偏向开发原型，门槛高于上面三个独立工具。

### 02 impeccable —— 给 AI 一套设计师的修改词汇
- 仓库：https://github.com/pbakaus/impeccable
- 星标：约 111.5k ｜ 协议：Apache-2.0 ｜ 官网：https://impeccable.style
- 用途：给 AI 编码 / 设计助手装一套专业设计词汇与审校规则，提前挡住"AI 味"。
- 类型：Agent Skill，需 Claude Code / Codex 等工作台加载。

### 03 ui-ux-pro-max —— 按行业生成整套配色字体
- 仓库：https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- 星标：约 152.5k ｜ 协议：MIT
- 中文教程镜像：https://github.com/bbylw/ui-ux-pro-max-skill-cn
- 用途：跨平台 UI/UX 设计智能，按行业出整套配色、字体、组件规范。
- 类型：Agent Skill。

### 04 taste-skill —— 先定美术方向再动手
- 仓库：https://github.com/senlindesign/taste-skill
- 星标：约 510 ｜ 协议：未标注
- 用途：反向拆解一个网站或参考作品的设计风格（配色、排版、取舍理由），先定方向再动手。
- 类型：Agent Skill。

### 05 huashu-design —— 一句话出能交付的设计
- 仓库：https://github.com/alchaincyf/huashu-design
- 星标：约 30.2k ｜ 协议：MIT
- 用途：在 AI 助手里打一句话，产出网页 / App 原型、宣传图、小红书图文、可编辑 PPTX、动画、信息图；内置 92 种带样张的风格库。
- 类型：Agent Skill。

### 06 guizang-ppt-skill —— 杂志风 / 瑞士风网页 PPT
- 仓库：https://github.com/op7418/guizang-ppt-skill
- 星标：约 30.2k ｜ 协议：AGPL-3.0
- 用途：生成杂志风、瑞士排版风格的 HTML 演示文稿。
- 类型：Agent Skill。

### 07 baoyu-skills —— 配图、排版、发公众号一条龙
- 仓库：https://github.com/JimLiu/baoyu-skills
- 星标：约 27.8k ｜ 协议：MIT
- 用途：宝玉的一组 Agent 技能合集，覆盖配图、排版、公众号内容等环节。
- 类型：Agent Skill（claude-skills / codex-skills 等）。

---

## 三、结合当前情况的建议

1. **现阶段能直接上手**：Upscayl（本地图片放大）、Excalidraw（手绘白板）、Penpot（网页版在线排版）。
2. **前 7 个技能包先收藏链接**；等以后使用 Claude Code、Codex、Cursor 这类 AI 编程工作台时，再按各自 README 安装加载。
3. **开源协议提醒**：AGPL-3.0（Upscayl、guizang-ppt-skill）对"修改后再对外提供服务"有开源要求；自己做内部设计稿一般不受影响，商用二次开发前先看协议原文。

---

### 核实方式
通过 GitHub 公开搜索接口（api.github.com）逐条比对仓库名称、描述、星标与开源协议；原帖为图文，条目名称以原帖标题文字为准。
