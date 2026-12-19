# hiccai-xhs

小红书现象级爆款与成瘾叙事操盘 Skill（v2.1）。融合 [`hiccai-baokuan`](https://github.com/laixi969-coder/hiccai-baokuan) 的「现象级爆款全案架构 + 渐进式披露（Progressive Disclosure）」、[`hiccai-storytelling`](https://github.com/laixi969-coder/hiccai-storytelling) 的「成瘾叙事心理学引擎（5 步留存链 / 5 拍 Hero Swap / 8 大认知偏差 / 7 道硬门禁）」与 `hiccai-xhs` 实战打磨的小红书流量打法，用于生成、改写、复盘与审核小红书图文笔记、短视频/产品发布片脚本、标题、封面大字报、Hook 折叠线、选题对标、评论点火与死忠粉 IP 策略。

## 安装（Claude Code）

```bash
curl -fsSL https://raw.githubusercontent.com/laixi969-coder/hiccai-xhs/main/install.sh | bash
```

安装完成后重启 Claude Code，输入 `/hiccai-xhs` 即可使用。

---

## v2.1 核心升级（融合 `hiccai-storytelling` 成瘾叙事引擎）

在 v2.0「1 个精炼主控 `SKILL.md` + 4 个按需加载规范 `references/*.md`」Progressive Disclosure 架构基础上，深度融入 Tuan Le 三部曲成瘾叙事心理学，并针对小红书「搜索 + 推荐 + 种草 + 信任」生态做了本土化校准（绝不生搬硬套）：

1. **小红书叙事场景校准边界（防硬套翻车）**：
   - **信息流推荐 / 故事种草 / 新品发布片 / Vlog**：满血执行 **去广告雷达 + Hero Swap（主角互换）**——首图/首帧不露硬广与产品怼脸，用户是主角（卢克），产品作为导师（尤达）在 `Turn` 节拍才登场闭合开篇悬念（契诃夫之枪响）。
   - **纯搜索攻略 / 测评清单 / 价格对比**：**搜索直给豁免**——严禁硬藏答案或硬藏产品，前 8 字锁主搜索词、图 2/前 1/3 直给结论，但仍严守用户处境为主角、先 `Proof` 后承诺、无情删废话与换名测试。
   - **高客单价 B2B / 强监管高信任行业（医疗/金融/法律/高端服务）**：新增**品牌与受众风险闸门**，弱化网红挑战壳与自嘲出丑，痛点锁死目标买家独有代价，主靠光环效应（`Proof → Promise → Plan`）与过程透明。
2. **短视频全面升级为 5 拍统一时间轴（`02-short-video.md`）**：打通 `Before → Break → Climb → Turn (Hero Swap) → Land` × `Stop → Stay → Feel → Finish → Send`，补齐视觉身份标签（权威捷径）、`但是/所以` 因果推进（禁流水账「然后」）、无情剪帧与 AI/产品发布片双 Few-Shot 示范。
3. **图文引入翻页叙事引擎（`01-graphic-note.md`）**：补齐图文 4~8 页双路径分流（Hero Swap 推荐故事 vs 搜索直给）、反向开场、Means-End 抽象词转具体成像词与宜家效应共创互动口。
4. **改稿与红队内嵌 7 道叙事硬门禁 + 4 步倒推手术法（`03-rewrite-audit-funnel.md`）**：将 7 道门禁（去广告雷达 / 权威捷径 / 但是所以 / 无情剪帧删句 / 换名测试 Name Test / 出丑严格后置 / 一句话复述）无缝嵌入五维 10 分制红队与 6 层漏斗第 ③④ 层诊断，新增「先定 Land → 反写 Before → 重排 Climb → 最后插 Turn」改稿手术法与抽象词→具体成像对照表。
5. **死忠粉 IP 沉淀与借壳半衰期（`04-topic-strategy.md`）**：对标闸门升级为「借壳（Format Steal）+ 破预期 + 半衰期轮换」；Stage 2 叠加 **换名测试（Name Test）** 与 **一句话复述（≤3 分句）**；策略模式内置 **8 大认知偏差小红书真执行 vs 伪执行对照表**（含 Hormozi 顺序、真劳动错觉、后置出丑、内群体暗语、宜家共创）。

---

## 模块按需加载架构

| 任务模式 | 按需加载文件 | 核心内容 |
| :--- | :--- | :--- |
| **图文 / 标题 / 封面 / Hook** | `hiccai-xhs/references/01-graphic-note.md` | 4~8 页图文分页与翻页因果引擎、3:4 首图与权威捷径、XHS-T01~T13 标题公式、5 大折叠线与反向开场、Few-Shot、扩散包 |
| **小红书短视频 / 口播 / 产品发布片** | `hiccai-xhs/references/02-short-video.md` | 5 拍统一时间轴（Hero Swap vs 搜索直给）、品牌风险闸门、7 门禁、导演级分镜表、B-roll、双 Few-Shot、扩散包 |
| **漏斗复盘 / 改稿 / 完播诊断 / 审核** | `hiccai-xhs/references/03-rewrite-audit-funnel.md` | 6 层漏斗诊断（只改最上游）、4 步倒推手术法、抽象词转具体成像、7 门禁 + 五维 10 分制红队 + 100 分深度体检 |
| **现象级全案 / 选题对标 / 死忠粉 IP** | `hiccai-xhs/references/04-topic-strategy.md` | 时代情绪洞察、借壳对标与半衰期、品牌风险闸门、三维度核弹切口（含换名测试）、8 大认知偏差真伪对照、栏目与发布时机 |

## 完整保留的小红书实战护城河

- **两条打法不串味**：人设/评论型保住口头禅、现场称呼和接话口（搜索词放正文前 100 字 + 标签 + 首评）；攻略/决策型人群或主搜索词进标题前 8 字。
- **六层漏斗先改上游**：有后台数据或反馈「没流量/完播低」时，优先定位曝光 → 点击 → 读完 → 互动 → 关注 → 转化，曝光低绝不先改标题。
- **推流机制与 CES 权重**：遵循阶梯流量池、前 1 小时定生死、`关注 > 评论 ≈ 转发 > 收藏 > 点赞` 与防降权红线。
- **七愿意输出闸门**：检查用户是否愿意停、点、看、存、评、转、关注。
- **去 AI 味说人话 + 商业安全边界**：严禁 AI 套话/书面腔/官方宣传腔/假网感词与违禁功效词，强制具体成像、后置真实缺点与适合/不适合人群。
- **证据分级（A/B/C）**：素材不足时用占位与「发布前核对」，绝不编造地址、价格、测试次数、转化率或体验。

## 触发方式与示例 Prompt

安装后，在 Claude Code 里输入 `/hiccai-xhs` 直接触发，或自然语言描述需求：

```text
帮我写个卖咖啡的小红书爆款。
```

```text
我想给自家无糖冷萃咖啡做一个小红书现象级爆款全案：主打3秒冷水冲开、比瑞幸便宜一半、但瓶身设计很土像药瓶，目标人群是每天下午2点犯困的打工人。
```

```text
帮我把这段很无聊的产品口播改写成50秒小红书爆款种草/发布片脚本，要求能直接拍：大家好，今天介绍我们全新推出的AI会议纪要工具，支持98%准确率转写、多语言识别、一键同步飞书，帮团队提升300%协作效率。
```

```text
我这条笔记发了两天，曝光 280，阅读 40，点赞 2。帮我把标题改爆一点。
```

```text
改这篇小红书：不是谁教你们在这儿这么看书的 对对对，就是本秘。账号叫景秘书。
```

更多测试样例（18 条，含 Hero Swap 改写、高客单 B2B 风险闸门、死忠粉 IP 8 大偏差规划）见 [`hiccai-xhs/test-prompts.json`](hiccai-xhs/test-prompts.json)。

## 工作流地图

```text
用户输入（素材 / 宽泛主题 / 原稿 / 后台数据）
    ├── 有数据/没量/完播低 → 6 层漏斗诊断（只改最上游，③④层叠加7门禁手术）
    └── 正常创作 / 策划
            ↓
      Stage 0：反向挖料门控（宽泛主题抛 3 问；素材足或要求直出则跳过）
            ↓
      Stage 1：时代情绪水位 + 借壳对标闸门 + 锁打法/风险闸门/主搜索词 + 证据分级
            ↓
      Stage 2：三维度「现象级核弹切口」（含换名测试与一句话复述；全案暂停/直出择优）
            ↓
      Stage 3：按需加载 1 份 references/*.md 生成成品 + [VIRAL_CLIPS]/[COMMENTS]/[SPREAD_PATH]
            ↓
      Stage 4：五维 10 分制红队（内嵌 7 道叙事硬门禁，任意单项 <8 强制重构 → 交付 ≥8.5 分终稿）
```

## 标题公式速查（XHS-T01 ~ T13）

- `XHS-T01`：人群前置 + 处境 + 结果
- `XHS-T02`：搜索词 + 限定 + 差异
- `XHS-T03`：数字清单 + 收藏指令
- `XHS-T04`：避坑 + 代价
- `XHS-T05`：反差 + 结果
- `XHS-T06`：真实体验 + 反转
- `XHS-T07`：嘴替 + 共鸣
- `XHS-T08`：判断 + 态度
- `XHS-T09`：后悔 / 相见恨晚
- `XHS-T10`：场景画面
- `XHS-T11`：平替 / 预算
- `XHS-T12`：提问互动
- `XHS-T13`：人设口头禅 + 现场（人设型主力）

## 如何更新

重新运行同一条命令即可，自动覆盖旧版（含 `references/` 模块）：

```bash
curl -fsSL https://raw.githubusercontent.com/laixi969-coder/hiccai-xhs/main/install.sh | bash
```

## 本地打包

仓库内置打包脚本，会将 `hiccai-xhs/SKILL.md`、`hiccai-xhs/references/` 和 `hiccai-xhs/test-prompts.json` 打成可上传的 skill zip：

```bash
bash tools/build-skill.sh
```

产物位置：`dist/skills/hiccai-xhs-版本号.zip`（版本号来自 [`VERSION`](VERSION)）。

## 目录结构

```text
.
├── README.md
├── VERSION
├── install.sh
├── results.tsv
├── .github
│   └── workflows
│       └── release.yml
├── tools
│   └── build-skill.sh
└── hiccai-xhs
    ├── SKILL.md
    ├── test-prompts.json
    └── references
        ├── 01-graphic-note.md
        ├── 02-short-video.md
        ├── 03-rewrite-audit-funnel.md
        └── 04-topic-strategy.md
```

## 说明

小红书爆款不能被任何工具保证。这个 Skill 的目标是把内容从「及格线模板」推向「现象级爆款潜质」：既有平台流量与搜索承接，又有时代情绪、成瘾叙事因果链、超级模因、真实肌理与红队 7 门禁把关。
