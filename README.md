# AIGC Pitch

把 AIGC 视频比赛的赛题和规则，变成 **由你指定数量的短片方向**，并给出首选、制作风险和取舍。适合已经拿到赛题、还在决定讲什么故事的创作者。

Turn a generative-AI video competition brief into **as many short-film concepts as you request**, with a recommendation, production risks, and trade-offs. Use it when you have the brief and are deciding what story to tell.

## 1. 加载 Skill / Load the skill

| 客户端 / Client | 用法 / How to load |
| --- | --- |
| 支持 Agent Skills / Supports Agent Skills | 导入仓库内的 `7an-aigc-pitch/` 文件夹，再按客户端的方式调用。<br>Import the `7an-aigc-pitch/` folder from this repository, then invoke it using your client's controls. |
| 能读取文件 / Can read files | 上传或引用 [SKILL.md](7an-aigc-pitch/SKILL.md)，请智能体按文件中的流程执行。<br>Attach or reference [SKILL.md](7an-aigc-pitch/SKILL.md) and ask the agent to follow its workflow. |
| 只支持文字 / Text only | 把 `SKILL.md` 全文粘贴到对话，再提供赛题。<br>Paste the full contents of `SKILL.md` into the chat, then provide the brief. |

调用方式因客户端而异。Skill 默认用中文输出；需要英文时，可在请求里指定。工作流程写在一个文件里，无需额外脚本或 API 密钥。

Invocation varies by client. The skill defaults to Chinese; request English in your prompt if needed. The workflow lives in a single file and requires no extra scripts or API keys.

## 2. 准备材料 / Gather your inputs

| 提供什么 / What to provide | 示例 / Examples |
| --- | --- |
| 赛题与硬性要求 / Brief and mandatory rules | 比赛公告、赛道、时长、必含元素、AIGC 素材比例。<br>Competition announcement, category, runtime, required elements, and minimum AI-generated content share. |
| 官方评审口径 / Official judging criteria | 评分表及已公开的权重。手头没有单独评分表时，也可以直接说明。<br>Judging criteria and published weights. If you have no separate scorecard, say so. |
| 制作条件 / Production constraints | 可用工具、剩余工期、预算或素材条件。<br>Available tools, time, budget, and assets. |

**候选数量由你决定。** 可以在提示词里直接写「给我 3 个方向」或「给我 6 个方向」。没写数量时，Skill 会先确认。下面的示例选择了 4 个。

**You choose how many concepts to get.** Ask for three, six, or another number in your prompt. The skill asks if you leave the number open. The example below requests four.

可以上传 PDF（含扫描件）、Word DOC/DOCX 或 PNG/JPG 截图。附件读取和 OCR 取决于客户端。如果某页打不开、看不清或有矛盾，Skill 会指出需要确认的条款。可以补发清晰页或粘贴原文。

You can upload a PDF (including scans), Word DOC/DOCX files, or PNG/JPG screenshots. Attachment reading and OCR depend on your client. If a page is unreadable or contains conflicting instructions, the skill will identify the rule to clarify. You can share a clearer page or paste the relevant text.

## 3. 跟做一遍 / Walk through an example

### 提交赛题 / Submit the brief

下例使用「广东非遗 ×《诗经》」赛题。加载 Skill 后，把公告作为附件提交，并补充你手上的工具和工期。

This example uses a brief that combines intangible cultural heritage from Guangdong with the *Book of Songs*. After loading the skill, attach the announcement and share your tools and timeline.

**中文提示词**

> 请用 7an-aigc-pitch 分析附件中的题目 2。选一项广东地方非遗，结合《诗经》意境，成片 60–90 秒、1080P、配字幕，按 100% AIGC 素材制作。我能用豆包、即梦和 RunningHub，有 15 天，手头没有单独评分表。若附件和我的说明冲突，请指出具体条款并先问我。信息齐全后，给出四个方向、各自优缺点、横向对比和首选理由。

**English prompt**

> Use 7an-aigc-pitch to analyze Brief 2 in the attachment. Choose one intangible cultural heritage practice from Guangdong and combine it with imagery from the Book of Songs. The film must be 60–90 seconds, in 1080p, with subtitles and 100% AI-generated materials. I have Doubao, Jimeng, and RunningHub, 15 days to produce the film, and no separate scorecard. If the attachment conflicts with my summary, identify the rule and ask me first. Once the key details are clear, propose four concepts, explain each one's strengths and weaknesses, compare them side by side, and recommend one.

### 读懂对比 / Read the comparison

输出按你指定的数量列出方向，每个包含主角的目标与两难、结尾、扣题画面、预估片长和最难生成的镜头。对比表使用同一套维度，包括扣题与赛规、故事与情绪、视觉辨识度和制作可行性。下面是简化的两行示例。

The output covers the number of concepts you requested. Each includes the protagonist's goal and dilemma, the ending, a shot that expresses the theme, estimated runtime, and the hardest shot to generate. The comparison uses shared criteria, including fit with the brief, story and emotion, visual distinctiveness, and production feasibility. Here are two abbreviated example rows.

| 方向 / Concept | 优势 / Strength | 短板 / Weakness |
| --- | --- | --- |
| 一匹布的两面 / Two Sides of the Cloth | 香云纱染整与离别都落在女儿的同一个选择上。<br>The daughter's choice connects the dyeing craft with the story of leaving home. | 高潮依赖翻飞的布料保持双面颜色和质感一致。<br>The climax depends on the moving cloth keeping distinct colors and consistent texture on both sides. |
| 门上的春天 / Spring on the Door | 两扇门上的桃花剪纸能用剪辑接成一枝，让观众看懂两个家的关系。<br>Matching peach-blossom cutouts connect the two homes in a single edit. | 剪刀、手指与纸边接触的特写容易失真。<br>Close-ups of scissors and fingers touching the paper can look wrong. |

阅读首选时，重点看它比最接近的备选强在哪、代价是什么，以及什么条件会让推荐改变。官方公布了权重就按官方权重衡量；没有权重时用文字比较。你可以要求加入会影响决定的维度，例如文化准确性或声音依赖。

When reading the recommendation, check what the top concept does better than its closest alternative, what it costs, and what would change the recommendation. The skill uses official weights when available and compares in words when weights are absent. You can ask it to add decision-relevant criteria such as cultural accuracy or reliance on sound.

### 收敛方向 / Narrow your options

如果还在两个方向之间犹豫，可以继续问：

If you're still deciding between two concepts, follow up with:

> 只对比《一匹布的两面》和《门上的春天》。按 15 天工期，分别说明最该先试的镜头、试不出来时会损失什么，以及什么情况下你会改推荐。

> Compare only Two Sides of the Cloth and Spring on the Door. Given my 15-day timeline, tell me which shot to test first for each concept, what the story loses if that shot fails, and what would make you change your recommendation.

默认交付止于选题推荐。确定方向后，可以把选中的故事梗概和关键画面带入下一步的剧本创作。

The default workflow ends with a concept recommendation. Once you've made your choice, use the selected synopsis and key image as inputs for scriptwriting.

## 仓库文件 / Repository files

- [SKILL.md](7an-aigc-pitch/SKILL.md) · 完整工作流程 / Full workflow instructions
- [Agent Skills 规范 / Agent Skills specification](https://agentskills.io/specification)
