# amazing-video

一套面向中文真人口播的视频剪辑与包装 Skill。让 Agent 按统一流程完成口播清理、字幕、信息卡、动态解释画面和成片交付。

本仓库提供工作流指令、视觉规范、设计模板、检查脚本和参考素材，**不是独立剪辑软件，也不是下载后就能直接渲染的视频工程**。实际制作需要支持 Skill 的 Agent，以及相应工具和权限。

## 选择你的剪辑方式

| 模式 | 怎么说 | 画面特点 |
| --- | --- | --- |
| 经典版 | 剪口播视频 / 简洁剪视频 / 简单剪视频 | 口播段保留真人和原背景，信息卡、截图、图表做局部悬浮；播放视频素材时只展示素材，不叠加真人 |
| 精剪视频（已验证的 2.1） | 精剪视频 / 精剪版 / 优美视频 / 精剪视频黑金版 / 精剪视频2.1 / 精剪2.1 | 黑金视觉，稀疏信息用半透明胶囊卡随口播逐条出现，复杂内容使用关系图、证据画布与同步真人小窗 |
| [精剪 2.2](package-talking-head-video/references/premium-v2.2.md) | 2.2精剪视频 / 精剪视频2.2 / 精剪2.2 | 真人连续缩入紫边小窗，稀疏信息随口播悬浮；全屏沿用黑金卡片，近黑渐变底上缓慢滚动 WILL，不另加顶部标题 |

2026-11-11，用户确认 2.1 已验证并合并为默认精剪流程。「精剪视频」和「精剪视频2.1」调用同一套规则，未指定版本的精剪项目记录 `editMode: premium-v2.1`。普通包装请求默认经典版。

精剪保留完整真人和原始背景，关键数字、简短比较和解释用深色半透明胶囊卡呈现。卡片根据实际留白选位，竖屏可用人物上方，横屏可用左右区域，并检查整个展示期间的手势、人脸和字幕避让。复杂图解或空间不足时使用黑金解释画布，配同步真人小窗。开头、关键判断、转场与结尾按内容节奏安排完整真人段落。具体规则见 [精剪 2.1 规范](package-talking-head-video/references/premium-v2.1.md)。

精剪在分镜阶段标出每个产品和人物的首次提及，准备对应产品图、官方 logo / 应用图标或真实人物图，并展示候选给用户确认。找不到正确素材时请用户上传。图片确认或由用户明确豁免后进入视觉制作与最终合成。每个对象在整条视频首次提及时展示一次，简称、别名与不同称呼合并计数。

已有项目继续使用其记录的模式和已批准布局。明确要求旧版 2.0 时使用 `premium-v2`。旧的 `premium-v2.1-experimental` 标识与参考入口保留给已有项目，未指定版本的新精剪项目使用 `premium-v2.1`。

## 封面制作

**简洁剪视频和精剪视频（含 2.1 同名调用）** 的完整交付默认包含两张通过验收的配套封面：**3:4 竖版**和 **4:3 横版**（宽:高）。用户指定只要某一版、其他比例或不做封面时，按要求交付。封面比例与视频画幅独立。

1. **本地抽取实拍帧。** 对比停顿和句尾附近的画面，优先选眼睛睁开、眉眼和嘴部放松的表情。保存原始帧和时间点。
2. **按题材设计封面。** 选一个能讲清主题的道具或场景，再决定配色和标题位置。例如讲 AI 工作流，可以用任务单、回放条和验收印章把「交代任务 → 核对结果」串起来。给人物面部和标题各留出清楚的空间。
3. **用内置 ImageGen 生成。** 实拍帧作为人物参考，另外标明主题素材或风格参考的用途，并给出准确标题、换行和封面比例。ChatCut 用于口播清理，封面出图由 ImageGen 完成。
4. **分别检查并交付。** 横版沿用竖版的标题、人物参考、主题和配色，按横向空间重新排版，避免直接拉伸或裁切竖图。逐张核对实际像素比例，并在手机缩图上检查标题、主题道具和人脸。保存各版封面、实拍帧及时间点、生成提示词。

只修改封面时，可以单独交付新版封面。完整规则见[封面工作流](package-talking-head-video/references/cover.md)。

## 工具分工与工作流

| 阶段 | 主要工具 | 任务与输出 |
| --- | --- | --- |
| 素材检查 | Agent、FFmpeg / ffprobe | 检查比例、旋转、清晰度、声音和色彩信息 |
| 口播清理 | ChatCut | 校正识别文字，删除重复与失败重录，压缩无意义停顿，对齐字幕 |
| 时间线冻结 | Agent | 确认清理后的真人素材，建立共享字幕与场景清单（EDL） |
| 视觉制作 | HyperFrames | 根据文案拆场景，制作信息卡、图解及其内部动画 |
| 最终合成 | Remotion | 管理画布、帧率、场景顺序、真人、字幕、视觉素材和声音 |
| 封面制作 | 本地抽帧、内置 ImageGen | 选实拍参考帧，按题材生成封面并检查手机缩图 |
| 验收与交付 | Agent 与各工具 | 检查真实画面、清晰度、字幕、音画同步和配套封面 |

素材流程：**ChatCut 清理并冻结口播 → HyperFrames 拆分镜、确定素材需求 → 优先用 Pixabay 搜索视频候选 → 查看实际片段并核对来源与授权 → 下载和截取 → HyperFrames 包装 → Remotion 合成**。两种模式播放视频素材时均直接展示素材，保持比例，不展示真人；口播声音与字幕可继续。找不到合适素材时，保留真人或图解，不硬塞镜头。

同一条视频尽量选用不同的 Pixabay 素材，避免通过换截取位置反复使用同一资源；有意重复时记录原因。素材画面默认不加左上角、右上角等位置的“示意”或分类标签，来源与授权保留在素材清单及交付说明。

画质优先保留原始细节：使用无损或视觉无损的口播中间文件，选择高画质素材版本，Remotion 交付采用 PNG 画面合成与高质量编码，并比较原片、中间文件和成片的实际细节。保持原画幅，不把低清素材放大后的尺寸当作恢复了高清细节。具体设置见[清晰度规范](package-talking-head-video/references/source-fidelity.md)。

背景音乐由每条视频单独选择，不自动沿用上一条视频的配乐决定或曲目；语义音效与背景音乐分别处理。

每次剪辑开始须读取[视频交付核对清单](package-talking-head-video/references/delivery-checklist.md)，在项目中逐阶段填写结果与证据，交付前完成适用项。清单包含清剪、官网信息、首次配图、遮挡、字幕、音画同步、画质、配乐、封面及工程交付。本人不叠首提图片。精剪品牌、产品和人物专用卡在图下显示名称，普通辅助配图保持原样。响应式卡片与全屏黑金版式见 [精剪 2.1 规范](package-talking-head-video/references/premium-v2.1.md)。

清剪交接必须核对实际解码的视频帧数与源片段的播放顺序：相邻片段重叠的一帧可能需要播放两次，不能合并去重。音频时长相同不代表画面同步。详见[逐帧交接规范](package-talking-head-video/references/timeline-integrity.md)；配套检查脚本支持恒定帧率、等速剪辑映射。官网证据须区分当前状态、历史功能和讲者分析，详见[官方素材规范](package-talking-head-video/references/official-sources.md)。

Pixabay API 密钥通过本机环境变量 `PIXABAY_API_KEY` 提供，不要写入仓库或项目文件。配置与回退方式见 [素材搜索规范](package-talking-head-video/references/broll-sourcing.md)。

口播时间线冻结后，HyperFrames 和 Remotion 不独立修改讲话节奏。若口播有改动，受影响的字幕和场景时间也要同步更新。

工具不可用时，应说明缺少的依赖及已完成部分，不静默换工具并声称流程完成。

## 安装与开始使用

### 在 Codex 中使用

1. 点击仓库的 **Code → Download ZIP**，解压。
2. 将其中完整的 `package-talking-head-video` 文件夹放入 Codex 的 `skills` 目录。默认位置是 `~/.codex/skills/`；设置了 `CODEX_HOME` 时，使用对应目录下的 `skills/`。
3. 确认目录为 `skills/package-talking-head-video/SKILL.md`，避免多嵌套一层仓库文件夹。
4. 安装并配置 ChatCut、HyperFrames 和 Remotion 对应的工具或插件、配套 Skills，以及必要的运行环境。完整包装还需要可用的内置 ImageGen。下载本仓库不会自动安装这些依赖。
5. 在新的会话中提供视频素材并调用 Skill。

已有同名 Skill 时，先备份并比较差异，避免覆盖自己的修改。

例如：

```text
使用 $package-talking-head-video，简洁剪这个视频。
保持原比例，信息卡和截图只做悬浮叠加，不遮挡人脸和字幕。
```

```text
使用 $package-talking-head-video，精剪这个视频，采用黑金版。
根据讲述节奏安排全屏真人与解释场景。
```

### 交给其他 Agent

提供完整的 Skill 文件夹，让 Agent 先阅读 [SKILL.md](package-talking-head-video/SKILL.md)，再按任务加载相应参考规范。

其他平台需使用该平台支持的 Skill 加载方式；不能仅凭放入文件夹就保证自动识别。工具接口、配套 Skills 和权限也需要在目标环境中确认。

## 横屏、竖屏与素材保护

- 横屏和竖屏均适用，默认保持源视频的实际显示比例和完整构图。
- 不因为平台习惯就自动裁切、拉伸、改成另一种画幅。
- 经典版在画面空闲区域放悬浮卡；空间不足时简化、拆分卡片或截取截图重点，不覆盖整个画面。
- 精剪复杂解释镜头的圆形小窗仅对局部呈现使用遮罩，不改变全屏真人母版。
- 不用低清预览代理充当最终素材；导出分辨率高不代表恢复了源画质。
- 默认开头采用动态真人加醒目标题，保护人脸、口型和字幕区域。
- 视频比例和封面比例独立：封面默认交付 3:4 竖版和 4:3 横版，需要 16:9 等规格时请明确说明。

## 字幕、颜色和字体

字幕以清理后的口播为准，按语义断句；重点数据保留数值、单位和限定条件。颜色用于区分数据、概念、行动、风险和收益，不随机给每个字上色。

在项目 `DESIGN.md` 中记录字体、配色、卡片样式、安全区域和动效。可从 [设计模板](package-talking-head-video/assets/DESIGN.template.md) 开始，根据素材调整，不照搬固定坐标。

仓库未附字体包。使用前请在制作环境中安装所选字体，并确认对应使用授权。

## 默认交付

完整包装任务包含：

- 最终 MP4 与配套封面（默认 3:4 竖版、4:3 横版）；
- 封面选用的真人原始帧、时间点和生成提示词；
- 可编辑 Remotion 工程；
- 清理后的 ChatCut 项目或真人视频；
- 校正后的字幕数据和场景清单；
- HyperFrames 视觉源文件及渲染素材；
- 简洁的验收说明。

仅诊断画质或色彩时，只检查并报告，不自动重新剪辑或渲染。

## 文件导航

| 文件或目录 | 用途 |
| --- | --- |
| [SKILL.md](package-talking-head-video/SKILL.md) | Agent 入口、模式选择和完整流程 |
| [style-system.md](package-talking-head-video/references/style-system.md) | 经典版视觉、字幕、标题与封面规范 |
| [broll-sourcing.md](package-talking-head-video/references/broll-sourcing.md) | 素材搜索、片段核对、来源授权记录与合成 |
| [premium-v2.1.md](package-talking-head-video/references/premium-v2.1.md) | 默认精剪、胶囊卡、自适应摆放与首次提及图片 |
| [premium-v2.md](package-talking-head-video/references/premium-v2.md) | 黑金视觉基础、复杂解释镜头与旧版 2.0 |
| [premium-finishing.md](package-talking-head-video/references/premium-finishing.md) | 精剪音效、强调色和微动画 |
| [cover.md](package-talking-head-video/references/cover.md) | 三个模式共用的 ImageGen 封面制作与验收流程 |
| [quality-checklist.md](package-talking-head-video/references/quality-checklist.md) | 成片与封面验收 |
| [color-pipeline.md](package-talking-head-video/references/color-pipeline.md) | HDR / SDR 与色彩处理 |
| [aroll-download.md](package-talking-head-video/references/aroll-download.md) | 清理后素材下载与完整性确认 |
| [scripts/](package-talking-head-video/scripts/) | 视频色彩与元数据检查脚本，需 Python 3 和 ffprobe |
| [assets/](package-talking-head-video/assets/) | 设计模板、参考图片及音效 |
| [agents/openai.yaml](package-talking-head-video/agents/openai.yaml) | Codex 界面与调用配置 |

## 使用与授权说明

本仓库尚未声明开源许可证。公开可访问不等于已授予任意复制、修改、分发或商业使用的许可；需要相应授权时，请先联系仓库作者。

参考图片、品牌标识、音效及外部链接内容可能涉及第三方权利。音效的来源记录见 [manifest.json](package-talking-head-video/assets/approved-sfx/manifest.json)，来源记录本身不构成再分发许可。使用或再分发相关素材前，应核实授权范围；不确定时替换为自己有权使用的素材。

Skill 中的参考样例用于解释视觉方法，不代表可以复制其他创作者的身份、作品或未经核实的事实。

