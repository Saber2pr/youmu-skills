---
name: pastel-line-art
description: 创作或修改淡彩线稿插图，保持极简黑色墨线、低饱和水彩点缀和带素描质感的米白背景。适用于用户指定淡彩线稿画风，或需要以这种风格为文章、演示文档制作场景插图；主体随内容选择。
---

# 淡彩线稿插图

## 画风

- 极简黑色墨线轮廓，柔和、低饱和的水彩淡彩点缀，干净米白底。
- 图片背景带素描风：用轻柔的铅笔线条、少量排线和纸张纹理表现环境，保持疏淡，不抢主体。
- 整体温暖、轻松、干净，按主题决定是否加入技术感。
- 主体根据文案和用户要求选择，不预设固定角色。
- 同一组图保持线条、配色和主体造型一致；已有参考图时延续其视觉特征。

## 按文案设计场景

一张图只讲一个可读场景。保留统一画风，根据文案选择主体、动作、情绪和环境，不反复套用同一个泛场景。

- **痛点**：画出具体阻碍，例如多步配置、等待、断开的流程；情绪贴合内容，不强行轻快。
- **方案**：表现问题解决后的状态，必要时用顺畅箭头连接少量步骤。
- **截图提问**：表现围绕截图进行提问或讨论的动作。
- **自动触发**：表现事件与后续动作之间的触发关系。
- **现场演示或邀请体验**：表现展示、邀请或共同尝试的动作。

这些是场景示例，按当前内容选择或设计，不作为固定清单逐一生成。

图中尽量不用生成的中文和复杂 UI；流程节点采用少量清晰图标。真实产品界面仍用真实截图或录屏，插图不充当实际效果的证据。

## 用图与生成节奏

- 用户只要单张插图时，直接围绕所需场景制作。
- 用于演示文档时，先量可用区域，再决定构图、尺寸和位置。适合开场前后对照、体验转折、演示邀请等关键叙事节点。
- 已有大截图、录屏、流程图或文字拥挤的页面，跳过插图。不要按页数机械铺满，也不要设固定配额。
- 一组图先确定插图清单与场景，再批量生成、筛选；已有合适素材时停止生成。
- 选择当前环境可用的图像生成或编辑工具，把画风、主体和本次场景写进提示词。延续已有形象时，向工具提供可用的参考图。
- 用户只要求提示词或场景方案时，交付相应内容，不额外生成图片。

## 提示词基底

保留下面的画风和画面气质，将方括号内容替换为本次主体与场景。按用途补充画幅、留白和构图要求。

> Minimalist line art style, simple black ink outlines with soft, muted watercolor pastel accents. An off-white background with a light pencil-sketch aesthetic: delicate graphite strokes, sparse hatching, and subtle paper texture suggesting the surroundings without competing with the subject. [Subject and specific action, setting, mood, or interaction that communicate one clear scene.] Keep linework, palette, and subject design consistent across the series. Warm, cozy, clean, lighthearted illustration vibe. Avoid complex UI and generated Chinese text.

## 落地与检查

- 集成到项目时，图片放在 `assets/illustrations/`，使用能说明场景的文件名和 `alt`。
- 幻灯片按 1920×1080 渲染检查；其他用途按实际目标尺寸检查。
- 检查线条、配色和主体造型是否一致，场景与情绪是否贴合文案，单张图是否只表达一个清晰场景。
- 检查背景是否有轻柔的素描笔触和纸张质感，且不干扰主体与文字阅读。
- 检查是否遮挡文字或真实素材、是否形成突兀色块，以及图标在实际尺寸下是否可读。
