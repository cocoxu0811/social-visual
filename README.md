# Social Visual Skill

从**白底产品图 + 参考图**出发，规划并生成 **Instagram / Facebook / TikTok / Threads / X** 五平台社媒产品宣传图。

借鉴 [ec-visual-skill](https://github.com/oldred-byte/ec-visual-skill) 的生产流程，针对社媒场景重新设计工作流、硬规则和交付物。

## 能做什么

- 规划 **11 张平台原生尺寸**社媒产品图
- 拆解参考图的视觉语言（光感、排版气质、商业温度）
- 按平台规格适配（4:5 / 9:16 / 16:9 等）
- 规划 IG 5 屏轮播叙事结构
- 同步规划各平台 caption hook
- 输出统一审核表 + 生成 prompt
- 可选：直接出图、验证、返工

## 默认 11 张交付物

| # | 资产 | 平台 | 尺寸 |
|---|------|------|------|
| 01 | Feed 主图 | Instagram | 1080×1350 |
| 02–06 | 轮播 5 屏 | Instagram | 1080×1350 |
| 07 | Story / Reel 封面 | Instagram | 1080×1920 |
| 08 | Feed 帖 | Facebook | 1080×1080 |
| 09 | 竖版静帧 | TikTok | 1080×1920 |
| 10 | Feed 帖 | Threads | 1080×1350 |
| 11 | Feed 图 | X | 1600×900 |

## 与 ec-visual 的差异

| 维度 | ec-visual | social-visual |
|------|-----------|---------------|
| 场景 | 电商主图 + 详情页 | 社媒宣传图 |
| 默认数量 | 5 + 10 | 11（跨 5 平台） |
| 核心格式 | Packshot / 详情屏 | Feed / Carousel / Story / Vertical |
| 文案 | 消费者视角详情文案 | 平台 caption + hook |
| 产品出现 | 按需，很多屏无包装 | 产品导向，≥7/11 可见 |
| 场景借鉴上限 | 30% | 40%（社媒更偏 lifestyle） |
| 硬规则 | Picture Solo | Scroll-Stop + Picture Solo |

## 知识来源

- **Sprinklr 社媒视觉策略** — 品牌色板、多格式、移动端优先
- **Instagram 轮播设计** — 4:5、一图一观点、封面 Hook、算法信号
- **Packshot 构图** — 意图优先、填满/留白、三分法、动感空间

## 安装

```bash
cp -R social-visual ~/.agents/skills/social-visual
```

或在 Cursor 中放到 `~/.cursor/skills/social-visual/`。

## 使用示例

```
用 social-visual skill，这是我的白底产品图和参考图，
帮我规划一套 Instagram + TikTok + X 的社媒产品宣传图。
```

```
只要方案，不要出图：分析产品和参考，输出统一审核表和 prompt。
```

## 仓库结构

```
social-visual/
├── SKILL.md
├── README.md
└── references/
    ├── input-routing.md
    ├── reference-analysis.md
    ├── visual-dna.md
    ├── color-adaptation.md
    ├── platform-specs.md
    ├── content-formats.md
    ├── composition-framing.md
    ├── visual-proof-grammar.md
    ├── caption-voice.md
    ├── instagram-carousel.md
    └── production-loop.md
```
