# GPT Image 2 提示词浏览器

下载地址：「GPT提示词浏览器」链接：https://pan.quark.cn/s/826ab00f896d
里面包含2个软件，一个是GPT的提示词浏览器，一个是GPT生图工作台。
> 一个专为 GPT Image 2 打造的桌面端提示词浏览与管理工具，收录 430+ 精选案例，支持一键复制、AI 生图、收藏管理与多平台 API 对接。

![Version](https://img.shields.io/badge/version-v1.9.3-blue)
![Cases](https://img.shields.io/badge/cases-430+-green)
![Platform](https://img.shields.io/badge/platform-Windows-orange)

---

## 功能特性

- **430+ 精选案例**：涵盖人像摄影、海报设计、角色创作、UI 设计、对比测评五大分类
- **双平台 AI 生图**：内置 RunningHub 与汇取云双 API 支持，6 分钟超时保护
- **11 种分辨率预设**：从 1:1 到 21:9 超宽，一键附加到提示词
- **提示词可编辑**：点击编辑即可修改提示词，保存后用于生图
- **收藏管理**：星标收藏喜欢的提示词，快速筛选查看
- **生图历史记录**：完整的生成记录，支持复用提示词和查看图片
- **对比模式**：98 组 GPT Image 2 vs banana2  side-by-side 对比展示
- **深色主题**：现代化深色 UI，高清 DPI 适配，可拖拽分割布局

---

## 截图展示

### 人像摄影

<p align="center">
  <img src="screenshots/portrait_01.jpg" width="45%" />
  <img src="screenshots/portrait_02.jpg" width="45%" />
</p>
<p align="center">
  <img src="screenshots/portrait_03.jpg" width="45%" />
  <img src="screenshots/portrait_04.jpg" width="45%" />
</p>

### 海报设计

<p align="center">
  <img src="screenshots/poster_01.jpg" width="45%" />
  <img src="screenshots/poster_02.jpg" width="45%" />
</p>
<p align="center">
  <img src="screenshots/poster_03.jpg" width="45%" />
  <img src="screenshots/poster_04.jpg" width="45%" />
</p>

### 角色创作

<p align="center">
  <img src="screenshots/character_01.jpg" width="45%" />
  <img src="screenshots/character_02.jpg" width="45%" />
</p>
<p align="center">
  <img src="screenshots/character_03.jpg" width="45%" />
  <img src="screenshots/character_04.jpg" width="45%" />
</p>

### UI 设计

<p align="center">
  <img src="screenshots/ui_01.jpg" width="45%" />
  <img src="screenshots/ui_02.jpg" width="45%" />
</p>
<p align="center">
  <img src="screenshots/ui_03.jpg" width="45%" />
  <img src="screenshots/ui_04.jpg" width="45%" />
</p>

### 对比测评（GPT Image 2 vs banana2）

<p align="center">
  <img src="screenshots/comparison_01.png" width="45%" />
  <img src="screenshots/comparison_02.png" width="45%" />
</p>
<p align="center">
  <img src="screenshots/comparison_03.png" width="45%" />
  <img src="screenshots/comparison_04.png" width="45%" />
</p>

---

## 使用方法

1. 下载压缩包并解压到任意目录
2. 运行 `GPT提示词浏览器.exe`
3. 在设置中配置 API Key（RunningHub / 汇取云）
4. 浏览案例，点击 **AI 生图** 即可生成图片

---

## 下载地址

> 由于项目包含大量图片资源，体积较大，请通过网盘下载完整版：

**[网盘下载地址]**下载地址：「GPT提示词浏览器」链接：https://pan.quark.cn/s/826ab00f896d

---

## 数据来源

- [awesome-gpt-image-2-prompts](https://github.com/EvoLinkAI/awesome-gpt-image-2-prompts) — 290 条社区精选案例
- 飞书社区案例 — 20 条中文实战案例
- 微信公众号 GPT Image 2 整理 — 36 条中文提示词
- GPT Image 2 vs banana2 对比测评 — 98 组 side-by-side 对比
后续持续更新
---

## 更新日志

### v1.9.3（2026-04-30）
- 修复跨电脑路径兼容问题（banana2 对比图与 AI 生图路径）
- 删除硬编码绝对路径，全部改为相对 BASE_DIR 的动态路径

### v1.9.2（2026-04-29）
- 汇取云 API 升级为 Images API 标准端点
- 增强图片下载鲁棒性（3 种下载方式 fallback）

### v1.9.1（2026-04-29）
- 重构分类体系，删除重复对比数据
- 公众号案例按内容重分到原有五大分类

### v1.9（2026-04-29）
- 案例库从 96 条扩展至 430 条
- 新增 98 组 GPT Image 2 vs banana2 对比案例

### v1.7（2026-04-27）
- 分辨率选项扩展至 11 种
- 6 分钟超时保护与历史记录状态追踪
- 新增软件图标与历史记录窗口

### v1.5（2026-04-26）
- 提示词可编辑
- 生图历史记录功能

### v1.4（2026-04-26）
- 可拖拽分割布局
- AI 生图进度展示
- 图片查看器

---

## 技术栈

- Python 3.12
- Tkinter（高清 DPI 适配）
- PIL / Pillow
- PyInstaller（单文件打包）

---

*本项目仅供学习交流使用，案例图片版权归原作者所有。*
