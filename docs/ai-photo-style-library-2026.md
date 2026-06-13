# AI 绘图与摄影修图风格库 2026

检索日期：2026-06-13

用途：把公开 AI 绘图、社媒修图、摄影趋势和摄影师作品观察，转成 `image-2` 项目可复用的修图风格语言。本文不复制任何在世创作者或摄影师的个人风格，只提炼通用视觉机制，便于后续写 prompt、批量修图和 QA。

## 使用原则

1. 先保真，后风格：保留人物身份、身体结构、服装、鞋型、logo 位置、真实材质和原始空间逻辑。
2. 用风格机制，不用创作者姓名：描述光线、构图、色彩、颗粒、镜头感、叙事方式，避免“完全模仿某摄影师”。
3. 风格要服务照片类型：生活照优先真实感，运动照优先动作与材质，产品照优先物体准确性，AI 海报才允许更强创意。
4. 明确不可改内容：脸、手脚、鞋款、衣服图案、品牌文字、球衣号码、背景关键地点。
5. 对 AI 生成或大幅改图保持标注意识：用于作品集、投稿、商业发布时，应记录 AI 修改范围。

## 总体趋势摘要

公开资料显示，2026 年的 AI 图像和摄影风格不再只追求“干净完美”。主流方向是“真实、有情绪、可叙事、可系列化”：一边使用 AI 提高效率、扩展画面和重构场景，另一边刻意保留胶片颗粒、轻微模糊、手持感、真实皮肤纹理和日常瞬间。

对本项目最有用的结论：

- AI 绘图：从炫技转向明确创意方向，常见于电影海报、复古胶片、玩具化人物、拼贴日记、角色连续叙事、超写实产品图。
- 摄影修图：从过度磨皮和滤镜感转向真实皮肤、自然光、街头/旅行叙事、电影感色彩、垂直移动端构图。
- 商业/产品图：AI 可用于扩背景、换氛围、生成广告场景，但必须锁定产品几何、材质、比例和阴影。
- 人像/生活图：最吃香的是“像真实记忆”的照片，而不是完美摆拍。

## 可调用风格 ID

这些 ID 已同步扩展到 `E:\VISUAL_code\image-2\skills\auto-photo-editing-pipeline\references\style-archetypes.md`。

| 风格 ID | 适用照片 | 视觉目标 | 关键控制 |
|---|---|---|---|
| `authentic-mobile-candid` | 日常、朋友、街拍、旅行 | 手机抓拍、自然表情、轻微不完美 | 竖幅、自然光、低磨皮、保留一点运动感 |
| `cinematic-story-frame` | 城市、夜景、咖啡馆、车内、人像 | 像电影剧照但仍真实 | 方向光、轻对比、冷暖分离、背景有故事 |
| `imperfect-film-memory` | 生活、旅行、复古情绪 | 胶片记忆感 | 颗粒、柔和高光、轻微褪色、不过度锐化 |
| `identity-editorial-portrait` | 头像、社媒形象照、穿搭 | 人物身份明确、气质更强 | 保留真实脸和身体，强化服装、姿态、环境线索 |
| `narrative-photo-series` | 一组旅行/活动/穿搭图 | 多图统一叙事 | 色温一致、构图节奏互补、保留细节过渡 |
| `tactile-sensory-product` | 鞋、配饰、食物、小物 | 材质可触摸、商业质感 | 微距细节、真实接触阴影、清晰纹理 |
| `hyperreal-ai-campaign` | 广告图、产品场景、创意社媒 | 超写实但有明确概念 | 真实材质加轻微理想化布光，避免塑料感 |
| `scrapbook-journal-collage` | 旅行、OOTD、生活记录 | 手账拼贴、社媒日记 | 纸张、胶带、边框、手写感图形，不造假文字 |
| `motion-still-energy` | 运动、舞蹈、跑步、街头动作 | 静图里有速度 | 运动拖影、姿态方向、环境线条、清晰主体 |
| `playful-character-poster` | 创意头像、玩具化、海报 | 有趣、角色化、社媒传播 | 包装/海报感、配件、角色主题，必须保留身份特征 |

## 风格细化

### authentic-mobile-candid

适合把普通照片修得更像真实社媒好图。不要变成棚拍。保留手持、抓拍、轻微动态、真实肤色和衣服褶皱。

Prompt 片段：

```text
Keep the uploaded photo believable and candid, like a strong mobile-first social photo. Preserve identity, outfit, body structure, and location cues. Use natural available light, realistic skin texture, slight handheld energy, clean but not over-polished color, and subtle background cleanup. Avoid plastic skin, fake studio lighting, and staged perfection.
```

### cinematic-story-frame

适合夜景、咖啡馆、车内、城市、街头人像。重点不是“大片滤镜”，而是让画面像一个故事片段。

Prompt 片段：

```text
Retouch the photo into a grounded cinematic story frame. Preserve the original subject and scene logic. Use directional light, gentle filmic contrast, warm highlights, cooler shadows, controlled saturation, and subtle subject separation. Keep it photographic, not a movie poster.
```

### imperfect-film-memory

适合旅行、朋友、生活记录、黄昏。核心是胶片记忆，不是脏或糊。

Prompt 片段：

```text
Give the image an imperfect film-memory finish: soft highlight rolloff, gentle grain, slightly muted color, natural contrast, and a nostalgic print feel. Preserve real detail in face, fabric, shoes, and background. Do not add heavy light leaks or fake damage unless requested.
```

### identity-editorial-portrait

适合把普通人像变成有个人视觉身份的形象照。核心是“这个人是谁”，不是磨皮换脸。

Prompt 片段：

```text
Create an identity-driven editorial portrait while preserving the person's real face, body proportions, outfit, and expression. Improve posture clarity, lighting direction, background order, and styling coherence. Keep skin texture realistic and avoid beauty-filter reshaping.
```

### narrative-photo-series

适合一批图统一风格。每张图不一定都要最强，但整组要像同一篇故事。

Prompt 片段：

```text
Edit this image as part of a coherent photo series. Match warm/cool balance, contrast, grain, and exposure rhythm with the rest of the set. Preserve the unique moment of this frame while making it feel connected to the same day, place, and story.
```

### tactile-sensory-product

适合球鞋、配饰、衣物细节、食品。强调材质、光、接触阴影和可触摸感。

Prompt 片段：

```text
Make the product feel tactile and premium. Preserve exact shape, colorway, logos, stitching, material panels, and proportions. Use believable softbox lighting, crisp micro-texture, clean contact shadows, and a restrained commercial background. Do not invent brand text or change the product design.
```

### hyperreal-ai-campaign

适合生成广告式背景或社媒主视觉。需要更强创意，但产品和人物不能失真。

Prompt 片段：

```text
Transform the image into a hyperreal AI-assisted campaign visual. Keep the subject/product accurate and physically believable. Add polished lighting, controlled atmosphere, refined background design, and high-end commercial detail. Avoid uncanny skin, impossible reflections, fake text, and over-smooth AI plastic texture.
```

### scrapbook-journal-collage

适合小红书/Instagram 日记感封面、多图分享、旅行或穿搭记录。不要生成不可读假文字。

Prompt 片段：

```text
Create a scrapbook journal collage based on the uploaded photo. Preserve the subject and outfit/product identity. Add tasteful paper texture, tape edges, small graphic cutouts, date-sticker feeling, and layered photo borders. Use abstract marks or blank labels instead of fake readable text.
```

### motion-still-energy

适合运动、跑步、球场、舞蹈、街头动作。主体要清楚，动感来自方向、边缘和环境。

Prompt 片段：

```text
Enhance the image with motion-still energy. Preserve anatomy, outfit, shoes, and the real action direction. Add subtle motion cues, rim light, crisp fabric texture, controlled background streaks, and athletic tension while keeping the subject readable and realistic.
```

### playful-character-poster

适合有创意的角色化头像、玩具包装、趣味海报。适合社媒传播，不适合正式证件或真实纪实。

Prompt 片段：

```text
Turn the subject into a playful character poster while preserving recognizable identity, outfit, key accessories, and pose direction. Use a clear character theme, collectible-poster composition, clean graphic hierarchy, and accessory details. Avoid copying real brand packaging or creating fake readable logos.
```

## 修图 prompt 组装模板

```text
Use the uploaded image as the source photo.

Preserve: person identity, natural anatomy, pose direction, outfit identity, shoe/product shape and colorway, existing logos/text placement, and the believable physical structure of the original scene.

Style archetype: <choose one style ID from this document>.

Apply: <paste the matching prompt fragment>.

Local details to preserve: <file-specific details>.

Negative prompts: no changed face, no extra fingers, no distorted hands or feet, no warped shoes, no changed logos, no fake readable text, no plastic skin, no impossible shadows, no over-smoothed AI look.
```

## 来源与映射

- OpenAI GPT Image prompting guide, 2026-04-21: high-fidelity photorealism, identity preservation, text rendering, image edit and multi-image workflows. https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide
- OpenAI image generation docs: image edit, mask, input fidelity, and edit workflow constraints. https://developers.openai.com/api/docs/guides/image-generation
- Midjourney Image Prompts docs: image references can guide content, composition, and color; text should specify missing details; references guide rather than copy. https://docs.midjourney.com/hc/en-us/articles/32040250122381-Image-Prompts
- Adobe 2026 Creative Trends: 2026 visual language balances innovation with intention, authentic storytelling, multisensory/tactile visuals, and AI-assisted creative worlds. https://business.adobe.com/resources/creative-trends-report.html
- Adobe Firefly AI image generation trends 2026: realism over perfection, AI as collaborator, authentic human-centric aesthetics, and generative fill/expansion workflows. https://www.adobe.com/uk/products/firefly/discover/ai-image-generation-trends.html
- TechRepublic 2026 viral AI photo editing trends: imperfect film look, action figure/chibi avatars, cinematic time travel, fake movie posters, scrapbook collages, motion effects, Y2K camcorder revival, character consistency storytelling. https://www.techrepublic.com/article/news-ai-photo-editing-trends-2026/
- Envato 2026 photography trends: cinematic photography, candid/authentic photography, mobile-first framing, drone/aerial, and social platform consumption patterns. https://elements.envato.com/learn/photography-trends
- PetaPixel/Aftershoot 2026 photography trends: authenticity, narrative images, analog popularity, AI as workflow efficiency, identity-driven photography. https://petapixel.com/2026/01/22/the-top-five-photography-trends-of-2026/
- LensCulture Portrait Awards 2026: contemporary portraiture emphasizes lived experience, identity, history, tenderness, documentary/invention boundaries. https://www.lensculture.com/photo-competitions/portrait-awards/2026/winners
- LensCulture competition FAQ: AI editing of original photography should be disclosed, and purely AI-generated work may be disallowed depending on context. https://www.lensculture.com/competitions/ap2026/faq
- LabKorner 2026 photography trends: authenticity, storytelling through series, print/physical image revival, proximity over exoticism. https://en.labkorner.com/blog/1682-the-trends-that-will-shape-photography-in-2026
