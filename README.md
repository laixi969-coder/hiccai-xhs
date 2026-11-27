# hiccai-xhs

小红书现象级爆款内容操盘 Skill（v2.0）。融合 [`hiccai-baokuan`](https://github.com/laixi969-coder/hiccai-baokuan) 的「现象级爆款全案架构 + 渐进式披露（Progressive Disclosure）」与 `hiccai-xhs` 实战打磨的小红书流量打法，用于生成、改写、复盘与审核小红书图文笔记、短视频脚本、标题、封面大字报、Hook 折叠线、选题对标、评论点火与账号策略。

## 安装（Claude Code）

```bash
curl -fsSL https://raw.githubusercontent.com/laixi969-coder/hiccai-xhs/main/install.sh | bash
```

安装完成后重启 Claude Code，输入 `/hiccai-xhs` 即可使用。

---

## v2.0 核心升级（融合 `hiccai-baokuan`）

本版本将原本单文件大长篇升级为 **「1 个精炼主控 `SKILL.md` + 4 个按需加载规范 `references/*.md`」** 的 Progressive Disclosure 架构，避免多模式指令混杂造成的注意力稀释，同时引入现象级爆款工业流水线：

1. **Stage 0 反向挖料门控**：输入仅有一句宽泛主题（且未要求直出）时，严禁直接脑补套路，先抛 3 个锋利问题挖真实反常识细节、生活场景痛点与主结果（附「按默认假设起跑」快捷出口）。
2. **Stage 1 时代情绪水位 + 对标打法锁定**：保留小红书「人设/评论型 vs 攻略/决策型」两条打法与对标闸门，并叠加社会集体情绪穿透，挖出大众压抑未说透的嘴替情绪。
3. **Stage 2 三维度「现象级核弹切口」（双轨门控）**：全案/探索态先输出 3 个锋利破圈方案（高概念钩子 / 时代情绪锚点 / 超级模因 / 社交货币与二创接口 / 商业不可替代测试）并暂停等用户拍板（嫌太安全追加第 4 个高冒险方案）；明确直出或局部任务则内部择优直接交付。
4. **Stage 3 按需加载单份规范 + 破圈扩散包**：
   - 图文升级为 **4~8 页逐页大字报排版**（画面构图 + 图上大字文案）+ Few-Shot 语感校准；
   - 完整交付统一含 `[HOOKS]` / `[MAIN_OUTPUT]` / `[VIRAL_CLIPS]`（3 大破圈切片）/ `[COMMENTS]`（首评+3 条点火话术）/ `[SPREAD_PATH]`（跨平台破圈路径）+ 七愿意设计。
5. **Stage 4 五维 10 分制红队审稿 & 强制推翻重写**：切换「冷漠滑屏用户 + 顶级操盘手」双视角对 5 大维度打分，**任意单项 `< 8` 分必须整段推翻重构**，交付全项 `≥ 8.5` 分的 2.0 终稿。

## 模块按需加载架构

| 任务模式 | 按需加载文件 | 核心内容 |
| :--- | :--- | :--- |
| **图文 / 标题 / 封面 / Hook** | `hiccai-xhs/references/01-graphic-note.md` | 4~8 页图文分页大字报、3:4 首图、XHS-T01~T13 标题公式、5 大折叠线模板、Few-Shot、扩散包 |
| **小红书短视频 / 口播脚本** | `hiccai-xhs/references/02-short-video.md` | 黄金 3 秒、5~8 秒钩子、导演级分镜表、B-roll、口播 Few-Shot、扩散包 |
| **漏斗复盘 / 改稿 / 红队审核** | `hiccai-xhs/references/03-rewrite-audit-funnel.md` | 6 层漏斗诊断（只改最上游）、人设原句保护、五维 10 分制红队 + 100 分深度体检 |
| **现象级全案 / 选题对标 / 账号策略** | `hiccai-xhs/references/04-topic-strategy.md` | 时代情绪洞察、对标闸门、三维度核弹切口、10 类形态表、选题卡、栏目与发布时机 |

## 完整保留的小红书实战护城河

- **两条打法不串味**：人设/评论型保住口头禅、现场称呼和接话口（搜索词放正文前 100 字 + 标签 + 首评）；攻略/决策型人群或主搜索词进标题前 8 字。
- **六层漏斗先改上游**：有后台数据或反馈「没流量」时，优先定位曝光 → 点击 → 读完 → 互动 → 关注 → 转化，曝光低绝不先改标题。
- **推流机制与 CES 权重**：遵循阶梯流量池、前 1 小时定生死、`关注 > 评论 ≈ 转发 > 收藏 > 点赞` 与防降权红线。
- **七愿意输出闸门**：检查用户是否愿意停、点、看、存、评、转、关注。
- **去 AI 味说人话 + 商业安全边界**：严禁 AI 套话/书面腔/官方宣传腔/假网感词与违禁功效词，强制保留真人颗粒与真实限制/适合人群。
- **证据分级（A/B/C）**：素材不足时用占位与「发布前核对」，绝不编造地址、价格、数据或体验。

## 触发方式与示例 Prompt

安装后，在 Claude Code 里输入 `/hiccai-xhs` 直接触发，或自然语言描述需求：

```text
帮我写个卖咖啡的小红书爆款。
```

```text
我想给自家无糖冷萃咖啡做一个小红书现象级爆款全案：主打3秒冷水冲开、比瑞幸便宜一半、但瓶身设计很土像药瓶，目标人群是每天下午2点犯困的打工人。
```

```text
帮我给一个杭州新开的咖啡馆写一篇小红书探店笔记，人均45，周末人不算多，适合一个人坐。
```

```text
我这条笔记发了两天，曝光 280，阅读 40，点赞 2。帮我把标题改爆一点。
```

```text
改这篇小红书：不是谁教你们在这儿这么看书的 对对对，就是本秘。账号叫景秘书。
```

更多测试样例见 [`hiccai-xhs/test-prompts.json`](hiccai-xhs/test-prompts.json)。

## 工作流地图

```text
用户输入（素材 / 宽泛主题 / 原稿 / 后台数据）
    ├── 有数据/没量 → 6 层漏斗诊断（只改最上游）
    └── 正常创作 / 策划
            ↓
      Stage 0：反向挖料门控（宽泛主题抛 3 问；素材足或要求直出则跳过）
            ↓
      Stage 1：时代情绪水位 + 对标闸门 + 锁打法/主结果/人群/主搜索词 + 证据分级
            ↓
      Stage 2：三维度「现象级核弹切口」（全案态暂停等选定；直出态内部择优）
            ↓
      Stage 3：按需加载 1 份 references/*.md 生成成品 + [VIRAL_CLIPS]/[COMMENTS]/[SPREAD_PATH]
            ↓
      Stage 4：五维 10 分制红队审稿（任意单项 <8 强制整段推翻重写 → 交付 ≥8.5 分 2.0 终稿）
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

小红书爆款不能被任何工具保证。这个 Skill 的目标是把内容从「及格线模板」推向「现象级爆款潜质」：既有平台流量与搜索承接，又有时代情绪、超级模因、真实肌理与红队把关。
