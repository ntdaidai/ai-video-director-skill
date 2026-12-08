# Video Director

### 先想清楚视频，再把提示词写成镜头。

一个从真实项目宣传片制作中提炼的 AI 视频创作 skill。帮助你按 **叙事流程 → 素材 → 提示词 → 模型与工具** 的顺序推进，把“做得高级一点”落实成具体的构图、动作、运镜和转场。

**[查看最终成片](https://github.com/ntdaidai/ai-video-director-skill/releases/tag/v1.0.0) · [阅读 Skill](skills/video-director/SKILL.md) · [镜头提示词手册](skills/video-director/references/prompt-playbook.md)**

[![最终视频画面预览](assets/cover.jpg)](https://github.com/ntdaidai/ai-video-director-skill/releases/download/v1.0.0/final-roadshow-1080p.mp4)

*点击图片下载原始最终成片。下方提供分镜预览，完整视频与便于传播的轻量版本均在 Release。*

![原片设备展示片段](assets/device-preview.gif)

## 这套 Skill 帮你做什么

- **主动提醒关键前置条件。** 开始制作时，先检查观众、核心结论、流程和素材；只询问真正缺失的信息。
- **按内容选择表现形式。** 3D 讲设备，2.5D 讲场景和角色，动态图解讲关系，真实界面证明功能。
- **将提示词写到可执行。** 明确主体在哪、怎样动、镜头怎样走、最后停在哪里、怎样接下一镜。
- **让迭代有落点。** 用“时间点 + 对象 + 目标结果 + 保留范围”修改，保存可继续编辑的材料。

它负责策划与表达，不绑定某个模型或视频工具。具体生成、动画、配音、剪辑与渲染由使用环境中的工具执行。

## 真实案例：水利巡管项目路演片

展示视频取自本项目最终“1124巡管用词定稿”：**2分08.53秒，1920×1080，30fps，普通话旁白**。主线从场景需求与设备感知，进入人员事件分级处置，再展示平台研判、反馈和归档。

![成片六个阶段](assets/storyboard.jpg)

这次制作中沉淀下来的做法包括：设备段使用空间与接地约束；情景段拆开底图、人物和状态；平台段使用真实截图并聚焦局部；转场沿形状与位置衔接；最后按时间点修正旁白空挡、镜头交接和术语。

案例展示制作方法与画面组织，不将情景动画作为真实事故记录，也不据此宣称业务效果。详见 [案例与版本说明](docs/case-study.md)。

## 使用

将本仓库中的 `skills/video-director` 文件夹复制到你的 Codex skills 目录，例如 `~/.codex/skills/video-director`。需要手动调用时：

```text
使用 $video-director 帮我做一支项目宣传片。
面向评委，约两分钟，已有设备照片、平台截图和一段案例材料。
先帮我检查流程和素材缺口，再给分镜与提示词。
```

Skill 保持自动选择可用；在宿主识别并加载它后，可在相关视频任务开始时主动提醒。它不建立定时提醒，也不要求每个局部修改重新回答完整策划问题。

其他支持文件式 skill 的助手也可按其约定加载 [SKILL.md](skills/video-director/SKILL.md)，实际兼容性取决于宿主。

## 一套可以带走的提示词结构

> 镜头目的 + 表现形式 + 参考素材 + 主体与空间关系 + 起始/动作/结束状态 + 运镜 + 视觉样式 + 转场 + 保持不变的要素 + 图层与输出要求。

例如设备镜头：

> 根据提供的设备图做3D产品展示。感知杆居中，无人机左侧，机器狗右侧并贴合台面。浅灰背景、柔和侧光。先展示全景，再让无人机缓慢升起，最后推进摄像头特写，以中央圆形开口接入事件场景。设备比例与外观保持一致，字幕独立叠加。

示例还覆盖 [2.5D 场景、动态图解、真实界面与定点修改](skills/video-director/references/prompt-playbook.md)。工具不支持的精确约束由可控动画或后期实现。

## 内容索引

| 内容 | 入口 |
| --- | --- |
| Skill 核心流程与提醒规则 | [SKILL.md](skills/video-director/SKILL.md) |
| 开工简报、素材表与分镜表 | [production-brief.md](skills/video-director/references/production-brief.md) |
| 可复制的镜头提示词与修改示例 | [prompt-playbook.md](skills/video-director/references/prompt-playbook.md) |
| 最终视频、轻量传播版与安装包 | [Release v1.0.0](https://github.com/ntdaidai/ai-video-director-skill/releases/tag/v1.0.0) |
| 项目案例与素材边界 | [case-study.md](docs/case-study.md) |
| 可直接分享的介绍文案 | [promotion.md](docs/promotion.md) |

## English

**Story first. Assets next. Shot-level prompts. Tools last.** Video Director is a Chinese-first skill for project films, product demos, and pitch videos. It turns creative intent into executable shots across 3D product scenes, layered 2.5D scenarios, motion graphics, and real UI demonstrations. Includes a real final film, prompt examples, a production brief, and targeted revision patterns. It orchestrates available production tools rather than generating video by itself.

## License

Skill instructions, documentation, and configuration: [MIT](LICENSE). Showcase video, extracted frames, logos, interfaces, and third-party materials are excluded from that license and are published for demonstration.
