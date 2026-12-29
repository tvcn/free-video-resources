# 免费可商用视频素材库 / Free Video Resources

> 不用打开网站，在 GitHub 上也能查：**141 条视频创作素材来源**（按 A/B/C/D 许可分级），以及 **16 份成片素材包与许可指南**。

本仓是 [TVCN](https://tvcn.org/) 的开源内容/数据仓之一，只对应素材站：

- 素材站：<https://res.tvcn.org/>（五步筛选向导 + 许可速览 + [成片素材包与许可指南](https://res.tvcn.org/guides/)）
- AI 原创免费素材库（CC BY 4.0）：<https://res.tvcn.org/ai-assets/>（9 个素材使用场景 M01–M09、许可与署名格式；首批真实素材包生产完成后才在 `ai-assets.json` 的 `packs` 中上架）
- 姊妹内容仓：
  - 学视频：[video-production-course](https://github.com/tvcn/video-production-course)
  - AI 做视频：[local-ai-video-production](https://github.com/tvcn/local-ai-video-production)
  - 影像史：[visual-media-history](https://github.com/tvcn/visual-media-history)
  - 看视频指南与直播/短剧数据：[video-watch-guide](https://github.com/tvcn/video-watch-guide)
- 完整机读目录：[CATALOG.md](CATALOG.md)
- 数据文件：`items.json`、`guides.json`、`ai-assets.json`（AI 原创素材包清单，当前 `packs: []`，只列用途与政策，没有虚构下载）
- 更新日期：2026-12-29

## 双许可（2026-12-29 起）

- **外部来源索引、分类与编辑说明**：CC BY-SA 4.0（本仓 `items.json`、`guides.json`、CATALOG 与页面文字）。
- **TVCN AI 原创素材文件**（`ai-assets.json` 中登记的素材包）：单独按 **CC BY 4.0** 提供——可免费商用、改编与再分发，但必须署名 TVCN、附来源与许可链接、注明是否修改。只收零条件宽松许可本地模型（Apache-2.0 / MIT / CC0 等）生成的干净通用素材；附条件模型（LTX-2.5、MiniMax H3、HunyuanVideo 1.5 等）的裸输出不入库。详见 `LICENSE` 与 <https://res.tvcn.org/ai-assets/license/>。

## 这里有什么

| 数据 | 条目 | 说明 |
| --- | ---: | --- |
| 素材来源 `items.json` | 141 | 9 类：视频与影片 14、音乐与配乐 18、音效与采样 17、图片与艺术 23、字体 20、模板与预设 16、3D 与模型 10、纹理与背景 11、图标与插画 12 |
| 素材包与许可指南 `guides.json` | 16 | 成片素材包（配乐、音效、字体、模板、剪辑清单）与 AI 生成素材/许可/署名/平台规则指南 |

## 许可分级怎么读

| 级别 | 名称 | 条目 | 能不能商用 | 要不要署名 |
| --- | --- | ---: | --- | --- |
| A | A · 可商用免署名 | 64 | 可商用 | 不强制 |
| B | B · 可商用需署名 | 33 | 可商用 | 必须 |
| C | C · 可商用有条件 | 43 | 有条件商用 | 看条款 |
| D | D · 仅非商用 | 1 | 仅非商用 | 看条款 |

- **A 级 · 可商用免署名**：许可明确允许商业使用且不强制署名，适合直接拿来做项目。
- **B 级 · 可商用需署名**：可商用，但必须按许可保留作者署名、来源或许可声明。
- **C 级 · 可商用有条件**：可商用但附带条件，或站点内混合许可需逐条核对，使用前务必读许可。
- **D 级 · 仅非商用**：仅允许个人、教育或研究等非商业场景，默认不进入推荐结果。

> 许可条款可能更新，**使用前请再次打开条目的官方许可链接核对**。本仓只做来源整理与条款摘要，不托管素材文件，也不构成法律意见。

## 素材来源（按类别）

- **🎬 视频与影片**（14 条）：实拍空镜、公共领域影片、开源动画与航天影像。
- **🎵 音乐与配乐**（18 条）：免版税配乐、CC0 公共领域音乐与署名免费曲库。
- **🔊 音效与采样**（17 条）：转场、环境、游戏与拟音素材，注意非商用与署名区分。
- **🖼️ 图片与艺术**（23 条）：实拍图、博物馆 CC0 藏品、公共领域艺术与 NASA 影像。
- **🔤 字体**（20 条）：可商用中文字体与开源字体库，附许可要点。
- **🧩 模板与预设**（16 条）：工程文件、UI 素材、视频模板与调色 LUT。
- **🧊 3D 与模型**（10 条）：Blender、CC0 扫描、航天与博物馆 3D 模型资产。
- **🧱 纹理与背景**（11 条）：CC0 PBR 材质、地球影像、图案与合成背景。
- **🎨 图标与插画**（12 条）：开源图标、Emoji 与可定制插画，适合包装和界面。

完整条目、许可链接、署名要求、商用边界与注意事项见 **[CATALOG.md](CATALOG.md)**。

## 成片素材包与许可指南

- **32 秒竖屏短故事素材包**（`short-story-32s`，1080×1920 · 30fps · 32s）：一个地点、一个角色、一次反转的 32 秒竖屏短片：画面、配乐、音效、字幕与调色五类素材按镜头表配齐，优先 A 级免署名来源。 站点页：<https://res.tvcn.org/guides/short-story-32s/>
- **20 秒产品广告素材包**（`product-20s`，16:9 与 9:16 两版 · 20s）：一条 20 秒产品种草或信息流广告：产品镜头、场景空镜、轻快配乐、干净的 UI 音效、可商用字体与统一调色，全部优先免署名来源。 站点页：<https://res.tvcn.org/guides/product-20s/>
- **45 秒知识解说素材包**（`explainer-45s`，16:9 · 45s · 旁白 + 图解）：一条 45 秒知识解说或原理演示：公共领域影像、开放馆藏图片、3D 模型、不抢旁白的垫乐与少量提示音，旁白优先自己录或用本地语音。 站点页：<https://res.tvcn.org/guides/explainer-45s/>
- **60 秒口播素材包**（`talking-head-60s`，1080×1920 · 60s · 人声为主）：一条 60 秒竖屏口播或访谈切片：B-roll 补画面、环境底噪与转场音、压得住的垫乐、高对比关键词大字、清晰字幕与一套线条图标。 站点页：<https://res.tvcn.org/guides/talking-head-60s/>
- **AI 生成素材许可指南：画面、配音与配乐能不能商用**（`ai-generated-assets`，6 步排查 · 3 类权利）：用 AI 生成画面、配音或配乐前，先分清三件事：工具条款、输入素材的权利、生成物的标注义务。本页给出一张排查表、六步流程和一条推荐路线：优先本地模型。 站点页：<https://res.tvcn.org/guides/ai-generated-assets/>
- **3 分钟旅行 Vlog 素材包**（`travel-vlog-3min`，1080×1920 + 1920×1080 · 24–30fps · 3min）：一条 3 分钟旅行短片：路线空镜、人物、环境声、配乐与竖版重构，按拍摄日程和许可等级选材。 站点页：<https://res.tvcn.org/guides/travel-vlog-3min/>
- **5 分钟婚礼高光素材包**（`wedding-highlight-5min`，1920×1080 · 25fps · 5min）：一场婚礼的高光短片：仪式/亲友/细节空镜、音乐与环境声分层，强调肖像授权和素材许可。 站点页：<https://res.tvcn.org/guides/wedding-highlight-5min/>
- **8 分钟微纪录片素材包**（`micro-doc-8min`，1920×1080 · 25fps · 8min）：8 分钟微纪录片：采访、环境空镜、历史资料与档案图片，按“可核来源 + 许可留证”组织素材。 站点页：<https://res.tvcn.org/guides/micro-doc-8min/>
- **90 秒活动快剪素材包**（`event-recap-90s`，1920×1080 · 25–30fps · 90s）：90 秒活动回顾：多机位现场、音乐节拍、环境声与字幕条，重点处理音乐授权和现场收音。 站点页：<https://res.tvcn.org/guides/event-recap-90s/>
- **90 秒新闻解说素材包**（`news-explainer-90s`，1080×1920 · 30fps · 90s）：90 秒新闻信息流：地图/图表、资料画面、字幕与配音，强调来源核验和资料画面许可。 站点页：<https://res.tvcn.org/guides/news-explainer-90s/>
- **60 秒校园公益片素材包**（`campus-psa-60s`，1920×1080 + 1080×1920 · 25fps · 60s）：60 秒校园公益宣传片：实拍、字幕、免费字体与音乐，重点列出未成年人出镜与音频许可检查。 站点页：<https://res.tvcn.org/guides/campus-psa-60s/>
- **字体商用许可怎么查**（`font-license-guide`，字幕/封面/印刷）：免费下载不等于可商用：区分个人/公司/嵌入/短视频封面/印刷，给出常见许可类型、核对步骤与替代字体表。 站点页：<https://res.tvcn.org/guides/font-license-guide/>
- **音乐授权、Content ID 与平台申诉**（`music-content-id-guide`，配乐/平台发行）：免版税/CC/平台曲库的区别，Content ID 怎么匹配、为什么会被下架或限流，商用视频的授权链与申诉步骤。 站点页：<https://res.tvcn.org/guides/music-content-id-guide/>
- **公共领域素材怎么确认**（`public-domain-guide`，档案/公版）：怎么判断作品是否进入公共领域：作者/出版年/国家/版本/扫描件；博物馆开放数据标签怎么读，公共领域不等于无肖像权。 站点页：<https://res.tvcn.org/guides/public-domain-guide/>
- **CC 协议与署名怎么写**（`cc-attribution-guide`，署名/改编）：BY / BY-SA / CC0 的区别，SA 对成片的影响，改编标记与不同平台的署名位置，附可直接复制的 TASL 格式。 站点页：<https://res.tvcn.org/guides/cc-attribution-guide/>
- **图库与素材站条款避坑**（`stock-license-traps`，条款/风险）：免版税≠免署名、禁止转售、禁止模板再分发、人物/建筑/品牌肖像、账号共享与平台终止条款，结合现有来源给真实对照表。 站点页：<https://res.tvcn.org/guides/stock-license-traps/>

> 看视频站的全球直播、热播短剧与观看指南数据已独立到 [video-watch-guide](https://github.com/tvcn/video-watch-guide)，本仓不再混放看视频数据。

## 目录结构

```text
free-video-resources/
├─ items.json               141 条素材来源（A/B/C/D 分级）
├─ guides.json              16 份成片素材包与许可指南
├─ README.md                本文件（自动生成）
├─ CATALOG.md               完整 Markdown 目录（自动生成）
└─ LICENSE                  数据整理许可与免责声明
```

## 如何贡献

1. 发现失效、改期或条款变化的来源：请同时给出官方页面与许可页链接，并注明核对日期。
2. 修改 JSON 时保持字段完整：素材条目需要 `licenseLevel`、`licenseName`、`licenseUrl`、`commercialUse`、`attribution`、`caution`、`verifiedAt`；指南需要保留 `slug`、`title`、`summary`、步骤/清单与可核对来源。
3. `README.md` 与 `CATALOG.md` 由 TVCN 构建脚本 `generator/v5/make-res-markdown.mjs` 生成，请勿手工改数量；改 `*.json` 后重新生成即可。

## 许可与免责声明

- 本仓的数据整理、分类结构与文字说明采用 **CC BY-SA 4.0**（见 [LICENSE](LICENSE)）。
- 各素材来源的许可归原平台与权利人，按其官方条款执行；本仓不授予任何第三方内容的额外权利。
- 本仓内容为编辑整理，**不构成法律意见**；商用、署名、肖像、商标与平台规则请以官方条款和专业意见为准。
