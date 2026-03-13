[English](README.md) | [中文](README-zh.md)

# 🏡 Vita Home Agency：将您的智能家居转变为“代理中心”

> **从“控制中心”到“代理中心”** - 传统的智能家居侧重于设备控制（如开灯、关空调）。Vita Home Agency 改变了这一模式，将重点转移到通过专门的 AI 代理完成家庭任务和家庭管理。

## 🚀 愿景与核心价值主张

智能家居的未来不仅仅是开灯或调节空调——它是关于管理家庭的“认知负担”。Vita Home Agency 将专业的 AI 技能直接带入您的私人环境，确保您家庭的数据仍然是您的资产，而不是暴露隐私的风险。

### 为什么选择 Vita Home Agency？

*   **减少心理负担：** 让代理记住下周的学校活动，或者自动补充家庭消耗品。
*   **跨代沟通桥梁：** 为老年人提供简单的语音交互界面，而后台的代理处理复杂的挂号、缴费等流程。
*   **隐私至上：** 专为 OpenClaw 本地化部署设计，确保您家庭的敏感数据（习惯、健康、日程）安全地保留在您的本地网络中。
*   **利用人口结构红利：** 满足现代家庭对数字康护和教育辅助日益增长的需求。

---

## 🎭 家庭代理阵容

我们首批专门的家庭代理解决了现代家庭生活中的核心痛点：

### 🎓 校园公告同步官 (`home-campus-notice-synchronizer.md`)
**痛点：** 家长在繁杂的班级群聊中错过关键的学校通知、作业提醒或缴费截止日期。
**解决方案：** 自动从微信/钉钉群中提取通知，去重，生成日历事件，并提醒家庭准备必要的材料。
**集成工具：** OpenClaw（消息抓取），Google 日历 / Apple 提醒事项 API。

### 🥗 全家膳食与物流管家 (`home-family-dietitian.md`)
**痛点：** 冰箱食物过期、不知每天吃什么（膳食计划疲劳），以及重复购买家庭消耗品。
**解决方案：** 根据家庭健康数据（例如，体脂秤读数、活动量）推荐食谱，并自动比较生鲜平台上的价格以补充库存。
**集成工具：** Gemini Vision（冰箱照片分析），外卖平台 API，Notion（库存管理）。

### 🗣️ 双语影子练习导师 (`home-bilingual-shadowing-tutor.md`)
**痛点：** 缺乏真实的口语练习环境，家长没有时间实时纠正发音。
**解决方案：** 根据兴趣自动从 YouTube 等平台获取每日新闻/教育视频，将它们分段以进行影子练习（Shadowing），并提供 AI 驱动的发音评估。
**集成工具：** YouTube 自动字幕，Azure Speech（多语种发音评估），OpenClaw（视频下载）。

### 🚗 座舱-家庭数字哨兵 (`home-cabin-home-sentry.md`)
**痛点：** 车辆座舱与家庭状态断层（例如，下班路上不知道孩子们是否已经回家）。
**解决方案：** 主动将家庭状态简报推送到汽车的智能车机系统（例如，“孩子们已经到家，开始上机器人课了”）。
**集成工具：** Home Assistant (HA)，车辆 API，OpenClaw（状态汇总）。

---

## ⚡ 快速入门与集成

Vita Home Agency 利用了 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) 提供的强大的转换和安装工具。

### 第 1 步：生成集成文件

首先，将原始的 `.md` 代理定义转换为与您喜欢的工具（OpenClaw、Claude Code、Cursor 等）兼容的格式。

```bash
./scripts/convert.sh
```

*(您也可以指定特定的工具，例如 `./scripts/convert.sh --tool openclaw`)*

### 第 2 步：安装代理

运行交互式安装程序，将生成的代理部署到您系统的 AI 工具中。

```bash
./scripts/install.sh
```

### 支持的平台

*   **OpenClaw** (推荐用于家庭隐私保护) -> `~/.openclaw/agency-agents/`
*   **Claude Code** -> `~/.claude/agents/`
*   **GitHub Copilot** -> `~/.github/agents/`
*   **Cursor** -> `.cursor/rules/`
*   **Aider, Windsurf, OpenCode, Qwen Code, 和 Gemini**

请参阅 `scripts/` 目录以获取完整的转换功能信息。

---

## 📜 许可证

MIT 许可证 - 可以免费使用，无论是商业还是个人用途。欢迎署名，但不是必须的。