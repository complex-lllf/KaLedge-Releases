# KaLedge 自定义扩展包制作规范（Schema v2）

KaLedge 支持通过标准 `.zip` 或 `.kaledge.zip` 离线压缩包动态扩展：
- **自定义学科**（如日语、法语、德语、信息学竞赛、音乐美术等；内置外语仅含英语）
- **自定义知识大类**（自动归类至 4 级目录：学段 → 年级 → 学科 → 知识大类）
- **自定义知识卡片**（支持公式原式+变式、文字精讲、深度详解、对比表格、易错点、口诀、课外拓展、SVG 矢量图解与内置动画）
- **自定义题库题目**（单选题、多选题、填空题、解答题、证明题，支持与知识卡片双向关联跳转）

---

## 一、压缩包标准目录结构

支持直接打包文件，也支持外层套一层同名文件夹（导入器会自动识别并剥离单层顶层目录，且自动忽略 `__MACOSX/` 与 `._*`）：

```text
my-pack.kaledge.zip
├── manifest.json             # 【必需】扩展包元数据
├── taxonomy.json             # 【可选】新增学科与知识大类定义
├── cards/                    # 【可选*】知识卡片 JSON（可放多个 .json，支持数组或单对象）
│   └── cards.json
├── questions/                # 【可选*】题库题目 JSON（可放多个 .json，支持数组或单对象）
│   └── questions.json
└── assets/                   # 【可选】离线 SVG 矢量图解资源
    └── diagrams/
        └── demo.svg
```

> `*` 注意：`cards/` 与 `questions/` 至少需要包含其中一项有效内容（支持“纯卡片包”、“纯题库包”或“卡片+题库混合包”）。

### 安全限制
- 严禁绝对路径或 `../` 路径穿越（Zip Slip 保护）
- 单文件大小上限：`10 MB`
- 压缩包总文件数上限：`2000`

---

## 二、`manifest.json` 规范（必需）

```json
{
  "schemaVersion": 2,
  "packId": "com.example.kaledge.japanese",
  "name": "高中日语核心助词与真题包",
  "version": "1.0.0",
  "author": "YourName",
  "description": "包含高考日语高频助词知识卡片与配套真题练习。",
  "createdAt": "2026-12-25T08:00:00Z"
}
```

| 字段 | 类型 | 必需 | 说明 |
| --- | --- | --- | --- |
| `schemaVersion` | `int` | 否（默认 `2`） | 规范版本号，`v2` 支持 `questions/` 题库目录 |
| `packId` | `string` | **是** | 全局唯一包 ID（推荐反向域名，如 `com.xxx.pack`） |
| `name` | `string` | **是** | 扩展包显示名称 |
| `version` | `string` | 否（默认 `1.0.0`） | 语义化版本号 |
| `author` | `string` | 否 | 作者名称 |
| `description` | `string` | 否 | 扩展包简介 |

---

## 三、`taxonomy.json` 规范（可选）

如果卡片或题目归属于**内置学科与大类**，可以不写 `taxonomy.json`。若需要新增学科（如日语、法语、信息学）或新增大类，按以下格式定义：

```json
{
  "subjects": [
    {
      "id": "japanese",
      "name": "日语",
      "stages": ["junior", "senior"],
      "colorValue": 4290910299,
      "iconName": "translate"
    }
  ],
  "categories": [
    {
      "id": "senior_japanese_particles",
      "subjectId": "japanese",
      "gradeIds": ["g10", "g11", "g12"],
      "name": "核心助词与句型",
      "description": "高考日语高频助词辨析与常用句型",
      "order": 1
    }
  ]
}
```

### 内置学段与年级 ID 速查
- **小学 (`primary`)**：`g1`（一年级）~ `g6`（六年级）
- **初中 (`junior`)**：`g7`（七年级）、`g8`（八年级）、`g9`（九年级）
- **高中 (`senior`)**：`g10`（高一）、`g11`（高二）、`g12`（高三）

### 内置学科 ID 速查
`math`（数学）、`chinese`（语文）、`english`（英语）、`physics`（物理）、`chemistry`（化学）、`biology`（生物）、`history`（历史）、`politics`（道法/政治）、`geography`（地理）、`science`（小学科学）。

---

## 四、`cards/*.json` 知识卡片规范

每个 `.json` 文件可以是**卡片对象数组 `[ {...}, {...} ]`** 或**单个卡片对象 `{...}`**：

```json
[
  {
    "id": "jp_g10_wa_vs_ga",
    "title": "助词「は」与「が」的核心辨析",
    "subtitle": "主题提示 vs 主语聚焦",
    "stageId": "senior",
    "gradeId": "g10",
    "subjectId": "japanese",
    "categoryId": "senior_japanese_particles",
    "categoryName": "核心助词与句型",
    "moduleTag": "高考日语必修",
    "scope": "core",
    "difficulty": 2,
    "summary": "「は」提示已知主题、重点在后半句；「が」聚焦未知主语、自然现象或能力对象。",
    "aliases": ["wa和ga", "日语助词"],
    "tags": ["高考日语", "助词辨析"],
    "prerequisiteIds": [],
    "relatedIds": [],
    "flashcard": {
      "front": "日语中「は」与「が」在信息焦点上有何核心区别？",
      "back": "「は」重在后面的叙述（已知主题）；「が」重在前面的主语（新信息、疑问词作主语）。"
    },
    "blocks": [
      {
        "type": "definition",
        "title": "核心规律",
        "content": "「AはBです」强调说明主题 A 的属性 B；疑问词作主语时只能用「が」。"
      },
      {
        "type": "formula",
        "title": "公式示例（理科适用）",
        "latex": "a^2 + b^2 = c^2",
        "variants": [
          { "label": "求直角边", "latex": "a = \\sqrt{c^2 - b^2}" }
        ]
      },
      {
        "type": "diagram",
        "title": "矢量图解（引用包内 SVG）",
        "assetPath": "assets/diagrams/demo.svg",
        "caption": "图解说明文字"
      }
    ]
  }
]
```

### 支持的 `scope` 取值
- `core`：课内核心
- `extension`：课外拓展（含大学先修拓展）
- `competition`：竞赛进阶

### 支持的 `blocks[].type` 模块类型
`definition`（定义/核心精讲）、`formula`（LaTeX 原式与 `variants` 变式）、`derivation`（深度详解/推导）、`example`（典型例题）、`comparison`（对比表格，需 `headers` 与 `rows`）、`pitfall`（易错警示）、`mnemonic`（记忆口诀）、`extension`（课外拓展）、`diagram`（`svg` 内联字符串或 `assetPath` 引用包内 `assets/*.svg`）、`animation`（内置交互动画 `animationId`）。

---

## 五、`questions/*.json` 题库题目规范（Schema v2 新增）

将题目 JSON 放入 `questions/` 目录，导入后会自动归类到**题库页**，并通过 `relatedCardIds` 与知识卡片建立**双向一键跳转**：

```json
[
  {
    "id": "q_jp_g10_wa_ga_01",
    "title": "疑问词作主语的助词选择",
    "stageId": "senior",
    "gradeId": "g10",
    "subjectId": "japanese",
    "categoryId": "senior_japanese_particles",
    "categoryName": "核心助词与句型",
    "questionType": "singleChoice",
    "difficulty": 1,
    "source": "高考日语模拟",
    "stem": "次の文の（　）に入る最も適当な助詞を選びなさい：\n「きのうのパーティーにだれ（　）来ましたか。」",
    "stemLatex": null,
    "options": [
      { "label": "A", "text": "は" },
      { "label": "B", "text": "が" },
      { "label": "C", "text": "を" },
      { "label": "D", "text": "に" }
    ],
    "answer": "B",
    "solution": "句中「だれ」（谁）是疑问词并充当主语，日语中疑问词作主语必须使用助词「が」。",
    "solutionLatex": null,
    "keyTakeaway": "口诀：疑问词作主语，一律用「が」不用「は」。",
    "relatedCardIds": ["jp_g10_wa_vs_ga"],
    "tags": ["高考日语", "助词辨析"]
  }
]
```

### 题目字段说明

| 字段 | 类型 | 必需 | 说明 |
| --- | --- | --- | --- |
| `id` | `string` | **是** | 题目全局唯一 ID |
| `title` | `string` | **是** | 题目标题（显示在列表与关联索引中） |
| `stageId` | `string` | **是** | `primary` / `junior` / `senior` |
| `gradeId` | `string` | **是** | `g1` ~ `g12` |
| `subjectId` | `string` | **是** | 内置学科 ID 或 `taxonomy.json` 中定义的自定义学科 ID |
| `categoryId` | `string` | **是** | 所属知识大类 ID |
| `questionType` | `string` | 否 | `singleChoice`（单选，默认）、`multipleChoice`（多选）、`fillBlank`（填空）、`shortAnswer`（解答）、`proof`（证明） |
| `difficulty` | `int` | 否 | `1`（基础）、`2`（进阶）、`3`（拔高）、`4`（竞赛） |
| `source` | `string` | 否 | 题目来源标签（如 `高考真题`、`中考经典`、`课内典型`） |
| `stem` | `string` | **是** | 题干正文 |
| `stemLatex` | `string` | 否 | 题干附带 LaTeX 数学/物理公式 |
| `options` | `array` | 选择题必需 | 选项数组，每项含 `label`（A/B/C/D）、`text` 及可选 `latex` |
| `answer` | `string` | **是** | 标准答案（单选如 `"B"`，多选如 `"AC"`，主观题写参考答案要点） |
| `solution` | `string` | **是** | 分步详细解析 |
| `solutionLatex` | `string` | 否 | 解析中的关键公式推导（LaTeX） |
| `keyTakeaway` | `string` | 否 | 易错点与核心解题思路提炼 |
| `relatedCardIds` | `string[]` | 否 | 关联的知识卡片 ID 列表（可填内置卡片 ID 或同包卡片 ID） |
| `tags` | `string[]` | 否 | 搜索标签 |

---

## 六、跨包引用内置卡片（前置依赖 / 关联卡片 / 题目绑定）

**支持！** 自定义扩展包中的知识卡片与题目可以直接引用**内置知识库或其他已启用扩展包**中的卡片 ID：

- **知识卡片前置依赖 (`prerequisiteIds`)**：可填入内置卡片 ID（例如 `"math_g8_pythagorean"`）或同包卡片 ID，详情页「前置依赖」会自动解析并支持一键跳转与 AI 诊断上下文注入。
- **知识卡片关联卡片 (`relatedIds`)**：同理，支持跨包双向跳转。
- **题库绑定知识点 (`relatedCardIds`)**：自定义题库中的题目可直接关联内置知识卡片 ID，在内置卡片详情页的「关联题目」索引中会自动显示该自定义题目！

### 如何获取内置卡片 ID
1. 在 KaLedge 应用内打开任意内置知识卡片，点击顶部操作栏的 **「复制 ID」** 按钮即可一键复制其精确 ID。
2. 应用内 **新建/编辑卡片** 页面也已内置 **「前置依赖卡片 ID / 关联卡片 ID」** 搜索选择器，可直接搜索勾选内置卡片。

### 常见内置卡片 ID 示例
- 勾股定理：`math_g8_pythagorean`
- 一元二次方程求根公式与韦达定理：`math_g9_quadratic_equation`
- 二次函数图像与性质：`math_g9_quadratic_function`
- 基本不等式：`math_g10_basic_inequality`
- 等差与等比数列：`math_g11_arithmetic_sequence`
- 导数求导法则：`math_g11_derivative_rules`
- 平抛运动与万有引力：`phys_g10_projectile_circular`
- 欧姆定律与电功率：`phys_g9_ohms_power`
- 洛伦兹力与法拉第电磁感应：`phys_g11_em_induction`
- 英语五大基本句型：`en_p5_ext_five_sentence_patterns`

---

## 七、导入冲突处理与快速上手

1. 在 KaLedge 应用内进入 **扩展包 → 导出标准模板**，即可一键导出官方自带的 `kaledge_sample_japanese.kaledge.zip`（同时包含自定义学科、卡片与关联题库），解压修改后重新压缩为 `.zip` 即可导入。
2. 当导入的卡片或题目 ID 与已有条目冲突时，应用提供三种策略：
   - **覆盖同名条目 (`overwrite`)**：以新包内容更新旧条目
   - **跳过冲突条目 (`skip`)**：仅导入新增条目，保留原有内容
   - **保留副本 (`keepCopy`)**：自动重命名 ID 保留双份
3. 已导入的扩展包支持随时**开关启用/停用**或**一键卸载**，不影响内置知识库与个人笔记。

---

<!-- BUILTIN_CARD_CATALOG_START -->

## 八、内置知识卡片 ID 完整目录（自动同步）

> 当前版本：`v0.8.0`（构建号 `0.8.0+8`） · 内置知识卡片共 **1207** 张 · 内置题库共 **665** 道。
> 本节由 `tools/sync_pack_spec_catalog.py` 自动生成；自定义扩展包中的 `prerequisiteIds`、`relatedIds` 与 `relatedCardIds` 可直接引用下表任意卡片 ID（建议使用浏览器 `Ctrl+F` 搜索标题或学科）。

### 学科统计
| 学科 ID | 学科名称 | 卡片数量 |
| --- | --- | ---: |
| `math` | 数学 | 245 |
| `chinese` | 语文 | 150 |
| `english` | 英语 | 122 |
| `physics` | 物理 | 154 |
| `chemistry` | 化学 | 113 |
| `biology` | 生物 | 118 |
| `history` | 历史 | 110 |
| `politics` | 道法 / 政治 | 92 |
| `geography` | 地理 | 89 |
| `science` | 小学科学 | 14 |

<details>
<summary><strong>数学（<code>math</code>）— 245 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `math_g1_shapes_intro` | 平面图形与立体图形的初步认识 | 一年级 | `primary_math_geometry` | 课内 |
| `math_g1_addition_subtraction_laws` | 加减法互逆关系与凑十法 | 一年级 | `primary_math_number_ops` | 课内 |
| `math_g1_number_bonds` | 20 以内进位加与退位减（破十法 · 平十法） | 一年级 | `primary_math_number_ops` | 课内 |
| `math_g1_odd_even_intro` | 奇数与偶数的奇偶性运算规律（小学数论启蒙） | 一年级 | `primary_math_number_ops` | 拓展 |
| `math_g1_clock_currency` | 认识钟表与人民币单位换算 | 一年级 | `primary_math_quantity` | 课内 |
| `math_g1_position_order` | 前后左右相对性与排队问题（含重叠与间隔） | 一年级 | `primary_math_quantity` | 课内 |
| `math_g2_observation_views` | 从不同方向观察物体（三视图启蒙） | 二年级 | `primary_math_geometry` | 课内 |
| `math_g2_perimeter_grid` | 不规则图形平移法求周长与等周比较 | 二年级 | `primary_math_geometry` | 拓展 |
| `math_g2_avg_division` | 平均分、除法的两种含义与乘法口诀逆用 | 二年级 | `primary_math_number_ops` | 课内 |
| `math_g2_mixed_operations` | 四则混合运算顺序与小括号优先级 | 二年级 | `primary_math_number_ops` | 课内 |
| `math_g2_mul_div_relations` | 乘除法互逆关系与带余除法 | 二年级 | `primary_math_number_ops` | 课内 |
| `math_g2_multiples_comparison` | “倍”的认识与和倍/差倍问题模型 | 二年级 | `primary_math_quantity` | 课内 |
| `math_g3_rect_square_perimeter_area` | 长方形与正方形的周长和面积 | 三年级 | `primary_math_geometry` | 课内 |
| `math_g3_fractions_intro` | 分数的初步认识、同分母加减与分数基本性质 | 三年级 | `primary_math_number_ops` | 课内 |
| `math_g3_multi_digit_mul_div` | 多位数乘除法竖式与积/商不变规律 | 三年级 | `primary_math_number_ops` | 课内 |
| `math_g3_units_conversion` | 小学全套计量单位换算总表（长度·面积·体积·质量·时间） | 三年级 | `primary_math_number_ops` | 课内 |
| `math_g3_age_problems` | 年龄问题三大不变规律（年龄差永不变） | 三年级 | `primary_math_quantity` | 课内 |
| `math_g3_elapsed_calendar` | 24 时计时法、跨日经过时间与闰年星期推算 | 三年级 | `primary_math_quantity` | 课内 |
| `math_g4_angles_parallel` | 角的度量与分类、平行与垂直及点到直线距离 | 四年级 | `primary_math_geometry` | 课内 |
| `math_g4_symmetry_transform` | 图形的轴对称、平移与旋转（含图解） | 四年级 | `primary_math_geometry` | 课内 |
| `math_g4_trapezoid_parallelogram` | 平行四边形易变形特性与梯形高/腰分类 | 四年级 | `primary_math_geometry` | 课内 |
| `math_g4_triangle_heights` | 锐角、直角、钝角三角形三条高的位置特征 | 四年级 | `primary_math_geometry` | 课内 |
| `math_g4_triangle_types` | 三角形三边关系与内角和定理 | 四年级 | `primary_math_geometry` | 课内 |
| `math_g4_decimals_shift` | 小数的性质、小数点移动规律与近似数 | 四年级 | `primary_math_number_ops` | 课内 |
| `math_g4_large_numbers` | 大数的读写、数位顺序表与四舍五入改写 | 四年级 | `primary_math_number_ops` | 课内 |
| `math_g4_operation_laws` | 五大运算律与减除运算性质 | 四年级 | `primary_math_number_ops` | 课内 |
| `math_g4_gauss_sum_ext` | 等差数列与高斯求和（课外拓展） | 四年级 | `primary_math_olympiad` | 拓展 |
| `math_g4_average_stats` | 平均数移多补少与加权平均数启蒙 | 四年级 | `primary_math_quantity` | 课内 |
| `math_g4_chicken_rabbit_models` | 鸡兔同笼、植树问题与盈亏问题（含全变式） | 四年级 | `primary_math_quantity` | 课内 |
| `math_g5_cube_nets` | 正方体 11 种展开图与相对面秒判口诀（含图解） | 五年级 | `primary_math_geometry` | 课内 |
| `math_g5_cuboid_volume` | 长方体与正方体的表面积和体积 | 五年级 | `primary_math_geometry` | 课内 |
| `math_g5_polygon_area` | 平行四边形、三角形与梯形面积 | 五年级 | `primary_math_geometry` | 课内 |
| `math_g5_decimal_mul_div` | 小数乘除法小数点定位与循环小数化分数（拓展） | 五年级 | `primary_math_number_ops` | 课内 |
| `math_g5_factors_gcd_lcm` | 因数与倍数、质数合数及最大公因数/最小公倍数 | 五年级 | `primary_math_number_ops` | 课内 |
| `math_g5_fractions_operations` | 异分母分数加减、分数乘除法与倒数全变式 | 五年级 | `primary_math_number_ops` | 课内 |
| `math_g5_divisibility_olympiad` | 数论整除特征与抽屉/容斥原理（课外拓展） | 五年级 | `primary_math_olympiad` | 拓展 |
| `math_g5_magic_square_ext` | 三阶幻方（洛书九宫格）核心性质与填法（课外拓展） | 五年级 | `primary_math_olympiad` | 拓展 |
| `math_g5_engineering_pipe` | 工程问题与进出水池交替工作模型 | 五年级 | `primary_math_quantity` | 课内 |
| `math_g5_motion_models` | 经典行程问题全模型（相遇·追及·流水·火车） | 五年级 | `primary_math_quantity` | 课内 |
| `math_g5_prob_possibility` | 随机事件可能性大小与游戏公平性 | 五年级 | `primary_math_quantity` | 课内 |
| `math_g5_simple_equations` | 简易方程与等式的两条基本性质 | 五年级 | `primary_math_quantity` | 课内 |
| `p6_core_math_travel_problems` | 小学行程问题全模型：相遇、追及与流水行船 | 五年级 | `primary_math_quantity` | 课内 |
| `math_g6_circle_sector` | 圆的周长、面积、圆环与扇形 | 六年级 | `primary_math_geometry` | 课内 |
| `math_g6_cylinder_cone` | 圆柱与圆锥的表面积和体积 | 六年级 | `primary_math_geometry` | 课内 |
| `math_g6_negative_numbers_line` | 负数的初步认识、数轴与相反数 | 六年级 | `primary_math_number_ops` | 课内 |
| `math_g6_circular_track_ext` | 环形跑道相遇与追及模型（课外拓展） | 六年级 | `primary_math_olympiad` | 拓展 |
| `math_g6_clock_angle_ext` | 钟表追及与夹角问题（分针每分钟追时针 5.5°·拓展） | 六年级 | `primary_math_olympiad` | 拓展 |
| `math_g6_composite_area_ext` | 割补法、容斥法求圆与正方形组合阴影面积（含图解·拓展） | 六年级 | `primary_math_olympiad` | 拓展 |
| `math_g6_newton_grass_ext` | 牛顿吃草问题与还原倒推模型（课外拓展） | 六年级 | `primary_math_olympiad` | 拓展 |
| `math_g6_pigeonhole_advanced` | 最不利原则与抽屉原理二次构造（课外拓展） | 六年级 | `primary_math_olympiad` | 拓展 |
| `math_g6_discount_tax_interest` | 折扣、成数、税率与银行利息公式全变式 | 六年级 | `primary_math_quantity` | 课内 |
| `math_g6_pie_bar_line_charts` | 条形、折线与扇形统计图选型及圆心角计算（含图解） | 六年级 | `primary_math_quantity` | 课内 |
| `math_g6_ratio_percentage` | 分数、百分数、比例与浓度/利润问题 | 六年级 | `primary_math_quantity` | 课内 |
| `math_g6_scale_proportion` | 比例尺、正比例与反比例判别 | 六年级 | `primary_math_quantity` | 课内 |
| `p6_core_math_work_concentration` | 小学工程问题与浓度配比公式 | 六年级 | `primary_math_quantity` | 课内 |
| `math_g7_absolute_value` | 绝对值的代数与几何意义及零点分段法 | 七年级 | `junior_math_algebra` | 课内 |
| `math_g7_exponent_laws` | 幂的五大运算法则与逆用变式（同底数幂 · 幂的乘方 · 积的乘方） | 七年级 | `junior_math_algebra` | 课内 |
| `math_g7_linear_equations` | 一元一次方程、二元一次方程组与不等式组含参讨论 | 七年级 | `junior_math_algebra` | 课内 |
| `math_g7_polynomial_formulas` | 乘法公式与因式分解（平方差·完全平方·十字相乘） | 七年级 | `junior_math_algebra` | 课内 |
| `math_g7_rational_ops_tricks` | 有理数混合运算与裂项/倒序/换元巧算 | 七年级 | `junior_math_algebra` | 课内 |
| `math_g7_scientific_notation` | 科学记数法、整式加减与同类项合并 | 七年级 | `junior_math_algebra` | 课内 |
| `math_g7_square_root` | 平方根、算术平方根与二次根式化简 | 七年级 | `junior_math_algebra` | 课内 |
| `p7_jm_01` | 数轴动点问题与两点距离公式 | 七年级 | `junior_math_algebra` | 课内 |
| `p7_jm_02` | 相反数、倒数与符号化简细节 | 七年级 | `junior_math_algebra` | 课内 |
| `p7_jm_03` | 整式加减“整体代入”与无关型参数题 | 七年级 | `junior_math_algebra` | 课内 |
| `p7_jm_04` | 一元一次方程整数解与同解问题 | 七年级 | `junior_math_algebra` | 课内 |
| `p7_jm_05` | 二元一次方程组消元与整体加减法 | 七年级 | `junior_math_algebra` | 课内 |
| `p7_jm_06` | 一元一次不等式性质与数轴解集画法 | 七年级 | `junior_math_algebra` | 课内 |
| `p8_j7m_01` | 有理数混合运算符号与乘方 (-2)² vs -2² | 七年级 | `junior_math_algebra` | 课内 |
| `p8_j7m_02` | 绝对值几何意义：\|x-a\| + \|x-b\| 最小值 | 七年级 | `junior_math_algebra` | 拓展 |
| `p8_j7m_03` | 科学记数法与精确度（万/亿/有效位数） | 七年级 | `junior_math_algebra` | 课内 |
| `p8_j7m_06` | 实数估值、平方根 vs 算术平方根陷阱 | 七年级 | `junior_math_algebra` | 课内 |
| `p7_jm_08` | 平面直角坐标系：象限符号、平移与坐标轴距离 | 七年级 | `junior_math_functions` | 课内 |
| `math_g7_angles_complement` | 余角、补角与对顶角性质及方位角 | 七年级 | `junior_math_geometry` | 课内 |
| `math_g7_coordinate_symmetry` | 平面直角坐标系象限符号与对称/平移规律（含图解） | 七年级 | `junior_math_geometry` | 课内 |
| `math_g7_parallel_lines_angles` | 平行线性质判定与高频拐点模型（猪蹄·铅笔·鹰嘴） | 七年级 | `junior_math_geometry` | 课内 |
| `p7_jm_07` | 相交线：对顶角、邻补角与点到直线距离 | 七年级 | `junior_math_geometry` | 课内 |
| `p8_j7m_04` | 线段与角“双解”分类讨论（无图几何题） | 七年级 | `junior_math_geometry` | 课内 |
| `p8_j7m_05` | 平行线“拐点模型”：猪蹄/铅笔头/鹰嘴模型 | 七年级 | `junior_math_geometry` | 课内 |
| `math_g7_polynomial_division_ext` | 多项式长除法与余式定理/因式定理（竞赛拓展） | 七年级 | `junior_math_stats_ext` | 拓展 |
| `p6_ext_math_euler_graph` | 图论入门：欧拉一笔画定理与多面体欧拉公式 V - E + F = 2 | 七年级 | `junior_math_stats_ext` | 拓展 |
| `p6_ext_math_pigeonhole` | 鸽巢原理（抽屉原理）与最不利原则 | 七年级 | `junior_math_stats_ext` | 拓展 |
| `math_g8_rational_equations` | 分式化简求值与分式方程增根/无解的本质区别 | 八年级 | `junior_math_algebra` | 课内 |
| `p6_ext_math_euclidean_gcd` | 辗转相除法（欧几里得算法）与裴蜀定理 | 八年级 | `junior_math_algebra` | 拓展 |
| `p8_j8m_04` | 因式分解“一提二套三十字”与彻底分解 | 八年级 | `junior_math_algebra` | 课内 |
| `p8_j8m_05` | 分式方程增根 vs 无解的本质区别 | 八年级 | `junior_math_algebra` | 课内 |
| `p8_j8m_06` | 二次根式化简：√(a²)=\|a\| 与分母有理化 | 八年级 | `junior_math_algebra` | 课内 |
| `math_g8_linear_inverse_func` | 一次函数 k, b 象限规律与反比例函数 k 的几何意义 | 八年级 | `junior_math_functions` | 课内 |
| `p8_j8m_07` | 一次函数 k, b 几何意义与与不等式/方程组交点 | 八年级 | `junior_math_functions` | 课内 |
| `math_g8_congruent_triangles` | 全等三角形与相似三角形判定及射影定理 | 八年级 | `junior_math_geometry` | 课内 |
| `math_g8_isosceles_bisector` | 等腰三角形“三线合一”、垂直平分线与角平分线 | 八年级 | `junior_math_geometry` | 课内 |
| `math_g8_pythagorean` | 勾股定理（毕达哥拉斯定理）与逆定理 | 八年级 | `junior_math_geometry` | 课内 |
| `math_g8_pythagorean_fold` | 勾股定理折叠问题与圆柱/长方体表面最短路径 | 八年级 | `junior_math_geometry` | 课内 |
| `math_g8_quadrilaterals_midsegment` | 特殊平行四边形判定与三角形/梯形中位线定理 | 八年级 | `junior_math_geometry` | 课内 |
| `math_g8_rotation_hand_in_hand` | 旋转全等“手拉手”模型与中心对称 | 八年级 | `junior_math_geometry` | 课内 |
| `p6_core_math_congruence_models` | 初中三角形全等五大判定与手拉手/半角模型 | 八年级 | `junior_math_geometry` | 课内 |
| `p7_jm_09` | 三角形三边关系与高、中线、角平分线性质 | 八年级 | `junior_math_geometry` | 课内 |
| `p7_jm_10` | 将军饮马最短路径六大变式 | 八年级 | `junior_math_geometry` | 课内 |
| `p7_jm_11` | 垂直平分线与角平分线双垂模型 | 八年级 | `junior_math_geometry` | 课内 |
| `p7_jm_12` | 矩形、菱形、正方形对角线性质全景对比 | 八年级 | `junior_math_geometry` | 课内 |
| `p8_j8m_01` | 全等三角形判定选型与 HL 斜边直角边陷阱 | 八年级 | `junior_math_geometry` | 课内 |
| `p8_j8m_02` | 角平分线与垂直平分线性质+辅助线构造 | 八年级 | `junior_math_geometry` | 课内 |
| `p8_j8m_03` | 将军饮马最短路径模型（对称点法） | 八年级 | `junior_math_geometry` | 拓展 |
| `p8_j8m_08` | 特殊平行四边形判定与“中点四边形”定理 | 八年级 | `junior_math_geometry` | 课内 |
| `math_g8_general_horse_ext` | 将军饮马最短路径、胡不归与费马点模型（含图解·竞赛拓展） | 八年级 | `junior_math_stats_ext` | 拓展 |
| `math_g8_heron_formula_ext` | 海伦公式与秦九韶三斜求积术（课外拓展） | 八年级 | `junior_math_stats_ext` | 拓展 |
| `math_g8_variance_outliers` | 中位数、众数与加权平均数在决策中的应用 | 八年级 | `junior_math_stats_ext` | 课内 |
| `p7_jm_13` | 样本统计量细节：平均数、中位数、众数、方差、极差 | 八年级 | `junior_math_stats_ext` | 课内 |
| `math_g9_quadratic_equation` | 一元二次方程求根公式与韦达定理 | 九年级 | `junior_math_algebra` | 课内 |
| `math_g9_quadratic_word_models` | 一元二次方程四大应用模型（增长率 · 握手/比赛 · 面积 · 利润） | 九年级 | `junior_math_algebra` | 课内 |
| `math_g9_root_distribution_ext` | 一元二次方程根的分布（数形结合四看判据·拓展） | 九年级 | `junior_math_algebra` | 拓展 |
| `p8_j9m_02` | 韦达定理对称代数式变形清单 | 九年级 | `junior_math_algebra` | 课内 |
| `math_g9_quadratic_function` | 二次函数图像、三种解析式与平移最值 | 九年级 | `junior_math_functions` | 课内 |
| `p7_jm_18` | 二次函数三种解析式灵活选用 | 九年级 | `junior_math_functions` | 课内 |
| `p8_j9m_01` | 二次函数平移、“左加右减”与区间最值 | 九年级 | `junior_math_functions` | 课内 |
| `p8_j9m_05` | 反比例函数 k 的几何意义（面积不变性） | 九年级 | `junior_math_functions` | 课内 |
| `math_g9_circle_positions` | 直线与圆、圆与圆的位置关系及切线判定（含图解） | 九年级 | `junior_math_geometry` | 课内 |
| `math_g9_circle_theorems` | 圆的核心定理组与圆幂定理（含拓展） | 九年级 | `junior_math_geometry` | 课内 |
| `math_g9_homothety_polygon` | 位似图形变换与正多边形外接圆/内切圆 | 九年级 | `junior_math_geometry` | 课内 |
| `math_g9_similar_models` | 相似三角形四大高频模型（A字 · 8字 · 子母 · 一线三等角） | 九年级 | `junior_math_geometry` | 课内 |
| `math_g9_slope_elevation_trig` | 仰角、俯角、方向角与坡度坡比应用（含图解） | 九年级 | `junior_math_geometry` | 课内 |
| `math_g9_trig_ratios` | 锐角三角函数与特殊角数值表 | 九年级 | `junior_math_geometry` | 课内 |
| `p6_core_math_circle_theorems` | 初中圆的核心定理：垂径·圆周角·切线长·四点共圆 | 九年级 | `junior_math_geometry` | 课内 |
| `p6_core_math_similarity_models` | 初中相似三角形：A字/8字/射影定理/一线三等角 | 九年级 | `junior_math_geometry` | 课内 |
| `p7_jm_14` | 旋转与中心对称图形判别 | 九年级 | `junior_math_geometry` | 课内 |
| `p7_jm_15` | 圆的切线证明两大标准辅助线套路 | 九年级 | `junior_math_geometry` | 课内 |
| `p7_jm_16` | 圆锥侧面展开图与扇形弧长面积转换 | 九年级 | `junior_math_geometry` | 课内 |
| `p7_jm_17` | 解直角三角形：仰角、俯角、方向角与坡度 i | 九年级 | `junior_math_geometry` | 课内 |
| `p7_jm_19` | 初中几何隐圆模型与定弦定角最值 | 九年级 | `junior_math_geometry` | 课内 |
| `p7_jm_20` | 胡不归与阿氏圆最值模型入门 | 九年级 | `junior_math_geometry` | 课内 |
| `p8_j9m_03` | 圆中辅助线四大铁律与垂径定理双解 | 九年级 | `junior_math_geometry` | 课内 |
| `p8_j9m_04` | 相似三角形五大基本模型（A字/8字/子母/一线三等角） | 九年级 | `junior_math_geometry` | 课内 |
| `p8_j9m_06` | 锐角三角函数坡度/坡比与仰角俯角建模 | 九年级 | `junior_math_geometry` | 课内 |
| `math_g9_apollonius_junior_ext` | 初中阿波罗尼斯圆（PA / PB = k）构造与最值（竞赛拓展） | 九年级 | `junior_math_stats_ext` | 拓展 |
| `math_g9_stats_probability` | 平均数、中位数、众数、方差与古典概型树状图 | 九年级 | `junior_math_stats_ext` | 课内 |
| `math_g10_basic_inequality` | 基本不等式链与柯西/琴生不等式（含竞赛拓展） | 高一 | `senior_math_func_calc` | 课内 |
| `math_g10_exp_log_functions` | 指数、对数运算法则、换底公式与反函数对称动画 | 高一 | `senior_math_func_calc` | 课内 |
| `math_g10_func_symmetry_periodicity` | 函数奇偶性、对称性与周期性双对称推周期全表 | 高一 | `senior_math_func_calc` | 课内 |
| `math_g10_function_domain_range` | 高中函数定义域四大限制与值域七大求法 | 高一 | `senior_math_func_calc` | 课内 |
| `math_g10_inequality_quadratic` | 一元二次不等式与分式/高次不等式穿针引线法 | 高一 | `senior_math_func_calc` | 课内 |
| `math_g10_power_functions` | 幂函数五大典型图像与第一象限规律（含图解） | 高一 | `senior_math_func_calc` | 课内 |
| `math_g10_sets_logic` | 集合运算、摩根律与充分必要条件 | 高一 | `senior_math_func_calc` | 课内 |
| `math_g10_zero_point_theorem` | 函数零点存在定理、二分法与零点个数转化 | 高一 | `senior_math_func_calc` | 课内 |
| `p6_core_math_exp_log_compare` | 指对幂函数比较大小与换底公式全景 | 高一 | `senior_math_func_calc` | 课内 |
| `p6_core_math_func_symmetry_period` | 高中函数四大性质综合：奇偶性、单调性、对称性与周期性 | 高一 | `senior_math_func_calc` | 课内 |
| `p7_sm_01` | 集合含参子集与空集讨论陷阱 | 高一 | `senior_math_func_calc` | 课内 |
| `p7_sm_02` | 抽象函数定义域的两大铁律 | 高一 | `senior_math_func_calc` | 课内 |
| `p7_sm_03` | 复合函数单调性“同增异减”与定义域优先 | 高一 | `senior_math_func_calc` | 课内 |
| `p7_sm_04` | 基本不等式“1 的代换”与配凑法细节 | 高一 | `senior_math_func_calc` | 课内 |
| `p7_sm_05` | 函数奇偶性与对称性/周期性推演 | 高一 | `senior_math_func_calc` | 课内 |
| `p7_sm_06` | 指数与对数比大小：中间量与糖水不等式 | 高一 | `senior_math_func_calc` | 拓展 |
| `p8_sm_01` | 全称量词与存在量词命题的否定 | 高一 | `senior_math_func_calc` | 课内 |
| `p8_sm_02` | 函数的零点存在定理与二分法细节 | 高一 | `senior_math_func_calc` | 课内 |
| `p6_ext_math_modular_arithmetic` | 同余模运算与费马小定理（整除与余数秒杀） | 高一 | `senior_math_prob_ext` | 拓展 |
| `math_g10_solid_geometry_sphere` | 立体几何外接球、内切球与祖暅原理 | 高一 | `senior_math_seq_geo` | 课内 |
| `math_g10_spatial_parallel_perp` | 空间点线面平行与垂直八大判定性质定理 | 高一 | `senior_math_seq_geo` | 课内 |
| `p6_core_math_3d_parallel_perp` | 空间线面平行与垂直核心判定及性质定理 | 高一 | `senior_math_seq_geo` | 课内 |
| `math_g10_law_of_cosines` | 正弦定理、余弦定理与解三角形全变式 | 高一 | `senior_math_trig_vec` | 课内 |
| `math_g10_triangle_range_ext` | 解三角形周长与面积最值/取值范围通法（拓展） | 高一 | `senior_math_trig_vec` | 拓展 |
| `math_g10_trig_aux_angle_ext` | 三角函数降幂与万能代换求最值全套变式 | 高一 | `senior_math_trig_vec` | 课内 |
| `math_g10_trig_graph_shift` | 三角函数 y = A sin(ωx + φ) 图像平移与伸缩（含动画） | 高一 | `senior_math_trig_vec` | 课内 |
| `math_g10_trig_identities` | 三角函数恒等变换、辅助角与单位圆动画 | 高一 | `senior_math_trig_vec` | 课内 |
| `math_g10_vectors` | 平面与空间向量数量积、投影与极化恒等式 | 高一 | `senior_math_trig_vec` | 课内 |
| `p8_sm_03` | 三角函数 ω 的取值范围（单调/零点/极值约束） | 高一 | `senior_math_trig_vec` | 课内 |
| `p8_sm_04` | 辅助角公式与三角恒等变换“凑角”技巧 | 高一 | `senior_math_trig_vec` | 课内 |
| `p8_sm_05` | 向量“奔驰定理”与三角形四心向量特征 | 高一 | `senior_math_trig_vec` | 拓展 |
| `p8_sm_06` | 解三角形“多解判断”与周长/面积最值（余弦+基本不等式） | 高一 | `senior_math_trig_vec` | 课内 |
| `math_g11_derivative_rules` | 导数求导法则、切线放缩与洛必达/泰勒拓展 | 高二 | `senior_math_func_calc` | 课内 |
| `math_g11_binomial_max_assign` | 二项式展开系数最大项与赋值法求和 | 高二 | `senior_math_prob_ext` | 课内 |
| `math_g11_complex_numbers` | 复数四则运算、共轭复数与复平面几何意义 | 高二 | `senior_math_prob_ext` | 课内 |
| `math_g11_full_prob_tree` | 全概率公式、条件概率乘法公式与马尔可夫链（含图解·拓展） | 高二 | `senior_math_prob_ext` | 课内 |
| `math_g11_hypergeometric_binomial` | 超几何分布 vs 二项分布辨析与期望方差性质 | 高二 | `senior_math_prob_ext` | 课内 |
| `math_g11_normal_curve_props` | 正态分布密度曲线对称性与 3σ 区间概率计算 | 高二 | `senior_math_prob_ext` | 课内 |
| `math_g11_permutations_combinations` | 排列组合、二项式定理与贝叶斯条件概率 | 高二 | `senior_math_prob_ext` | 课内 |
| `math_g11_regression_chi2` | 一元线性回归方程、相关系数 r 与独立性检验 χ² | 高二 | `senior_math_prob_ext` | 课内 |
| `p6_core_math_binomial_theorem` | 二项式定理通项、系数和赋值法与最值 | 高二 | `senior_math_prob_ext` | 课内 |
| `p6_core_math_combinatorics` | 排列组合高频策略：捆绑、插空、分组分配与隔板法 | 高二 | `senior_math_prob_ext` | 课内 |
| `p6_ext_math_inclusion_exclusion` | 容斥原理（三元交并公式与欧拉函数直觉） | 高二 | `senior_math_prob_ext` | 拓展 |
| `p7_sm_12` | 二项式定理：特定项系数与赋值法求和 | 高二 | `senior_math_prob_ext` | 课内 |
| `p8_sm_13` | 排列组合：捆绑/插空/隔板法与涂色问题 | 高二 | `senior_math_prob_ext` | 课内 |
| `p8_sm_14` | 错位排列数 D_n 与二项式整除余数问题 | 高二 | `senior_math_prob_ext` | 拓展 |
| `math_g11_arithmetic_sequence` | 等差与等比数列通项、求和及裂项/错位相减 | 高二 | `senior_math_seq_geo` | 课内 |
| `math_g11_circle_chord_polar` | 直线与圆切点弦方程、公切线与圆系方程（拓展） | 高二 | `senior_math_seq_geo` | 拓展 |
| `math_g11_conic_ellipse` | 椭圆标准方程、离心率与焦点三角形 | 高二 | `senior_math_seq_geo` | 课内 |
| `math_g11_conic_hyperbola_parabola` | 双曲线渐近线与抛物线焦点弦二级结论 | 高二 | `senior_math_seq_geo` | 课内 |
| `math_g11_ellipse_hyperbola_unified` | 圆锥曲线统一定义（焦半径离心率第二定义·拓展） | 高二 | `senior_math_seq_geo` | 拓展 |
| `math_g11_line_circle` | 直线、圆的方程与点到直线距离公式 | 高二 | `senior_math_seq_geo` | 课内 |
| `math_g11_parabola_archimedes_ext` | 抛物线光学性质、阿基米德三角形与焦点弦（拓展） | 高二 | `senior_math_seq_geo` | 拓展 |
| `math_g11_sequence_sum_methods` | 数列求和七大通法（分组·倒序·裂项·错位相减·并项） | 高二 | `senior_math_seq_geo` | 课内 |
| `math_g11_spatial_distance_vol` | 立体几何等体积法求点到平面距离与异面直线距离 | 高二 | `senior_math_seq_geo` | 课内 |
| `p6_core_math_solid_spheres` | 立体几何外接球与内切球五大经典模型 | 高二 | `senior_math_seq_geo` | 课内 |
| `p6_ext_math_fibonacci_golden` | 斐波那契数列、黄金分割比 φ 与爬楼梯模型 | 高二 | `senior_math_seq_geo` | 拓展 |
| `p7_sm_08` | 圆锥曲线“设而不求”韦达定理与弦长公式 | 高二 | `senior_math_seq_geo` | 课内 |
| `p7_sm_09` | 椭圆与双曲线“点差法”中点弦斜率积 | 高二 | `senior_math_seq_geo` | 拓展 |
| `p7_sm_10` | 数列求通项：累加法、累乘法与构造等比 | 高二 | `senior_math_seq_geo` | 课内 |
| `p7_sm_11` | 数列求和：错位相减、裂项相消与奇偶并项 | 高二 | `senior_math_seq_geo` | 课内 |
| `p8_sm_07` | 立体几何外接球四大模型（墙角/圆柱/正棱锥/对棱相等） | 高二 | `senior_math_seq_geo` | 拓展 |
| `p8_sm_08` | 立体几何截面问题（平行公理+延长交线） | 高二 | `senior_math_seq_geo` | 拓展 |
| `p8_sm_09` | 圆与直线：圆系方程、切线长与阿波罗尼斯圆 | 高二 | `senior_math_seq_geo` | 拓展 |
| `p8_sm_10` | 椭圆/双曲线焦点三角形面积二级结论 | 高二 | `senior_math_seq_geo` | 拓展 |
| `p8_sm_11` | 抛物线焦半径与焦点弦四大经典性质 | 高二 | `senior_math_seq_geo` | 拓展 |
| `p8_sm_12` | 等差/等比数列性质与“片断和”二级结论 | 高二 | `senior_math_seq_geo` | 课内 |
| `uni_math_characteristic_eq` | 特征方程法求解二阶线性递推数列 | 高二 | `senior_math_seq_geo` | 拓展 |
| `math_g11_spatial_vector_angles` | 空间向量建系求异面直线角、线面角与二面角 | 高二 | `senior_math_trig_vec` | 课内 |
| `p6_ext_math_complex_rotation` | 复平面乘法即“模长相乘、幅角相加”（秒解几何旋转） | 高二 | `senior_math_trig_vec` | 拓展 |
| `p6_ext_math_matrix_transform` | 二维矩阵与线性变换几何直觉（旋转/伸缩/反射） | 高二 | `senior_math_trig_vec` | 拓展 |
| `p7_sm_07` | 空间向量法求二面角余弦值的符号判定 | 高二 | `senior_math_trig_vec` | 课内 |
| `uni_math_cross_product` | 空间向量叉积（外积）与法向量/体积秒杀法 | 高二 | `senior_math_trig_vec` | 拓展 |
| `uni_math_euler_formula` | 欧拉公式 e^{iθ} = cosθ + i sinθ（三角恒等式总开关） | 高二 | `senior_math_trig_vec` | 拓展 |
| `math_g12_definite_integral_ext` | 牛顿-莱布尼茨公式、定积分求面积与数学归纳法（课外拓展） | 高三 | `senior_math_func_calc` | 拓展 |
| `math_g12_derivative_isomorphism_ext` | 导数同构法、极值点偏移与隐零点代换（高三压轴拓展） | 高三 | `senior_math_func_calc` | 竞赛 |
| `math_g12_lagrange_lhospital_ext` | 拉格朗日中值定理、洛必达法则与麦克劳林展开（竞赛拓展） | 高三 | `senior_math_func_calc` | 竞赛 |
| `p6_ext_math_mental_approx` | 无计算器手算近似：线性近似、牛顿迭代与 72 法则 | 高三 | `senior_math_func_calc` | 拓展 |
| `p7_sm_13` | 导数研究极值与最值：极值点判定充要条件 | 高三 | `senior_math_func_calc` | 课内 |
| `p7_sm_14` | 导数恒成立问题：参变分离与端点效应 | 高三 | `senior_math_func_calc` | 拓展 |
| `p7_sm_15` | 导数同构思想：e^x 与 ln x 跨阶放缩与配对 | 高三 | `senior_math_func_calc` | 拓展 |
| `p7_sm_16` | 导数零点问题：隐零点代换（设而不求） | 高三 | `senior_math_func_calc` | 拓展 |
| `p8_sm_16` | 导数构造抽象函数 f(x) 与 f'(x) 配对模板 | 高三 | `senior_math_func_calc` | 拓展 |
| `p8_sm_17` | 极值点偏移问题（对称构造法 & 对数均值不等式） | 高三 | `senior_math_func_calc` | 拓展 |
| `p8_sm_18` | 对称双变量问题（比值换元法） | 高三 | `senior_math_func_calc` | 拓展 |
| `p8_sm_22` | 导数切线公切线问题与两曲线距离最值 | 高三 | `senior_math_func_calc` | 课内 |
| `uni_math_definite_integral` | 定积分与牛顿-莱布尼茨公式（曲边面积与物理变力做功） | 高三 | `senior_math_func_calc` | 拓展 |
| `uni_math_jensen_inequality` | 琴生不等式（Jensen’s Inequality）与凹凸函数 | 高三 | `senior_math_func_calc` | 拓展 |
| `uni_math_lagrange_multipliers` | 偏导数与拉格朗日乘数法（多元条件最值通杀） | 高三 | `senior_math_func_calc` | 拓展 |
| `uni_math_lagrange_mvt` | 拉格朗日中值定理与极值点偏移洞察 | 高三 | `senior_math_func_calc` | 拓展 |
| `uni_math_lhopital` | 洛必达法则（L’Hôpital’s Rule）与端点效应秒杀 | 高三 | `senior_math_func_calc` | 拓展 |
| `uni_math_taylor_maclaurin` | 泰勒展开与麦克劳林级数（导数不等式放缩总纲） | 高三 | `senior_math_func_calc` | 拓展 |
| `math_g12_cauchy_jensen_ext` | 柯西不等式、琴生不等式与复数欧拉公式（竞赛拓展） | 高三 | `senior_math_prob_ext` | 竞赛 |
| `math_g12_chebyshev_rearrangement_ext` | 排序不等式与切比雪夫不等式（竞赛拓展） | 高三 | `senior_math_prob_ext` | 竞赛 |
| `math_g12_sampling_histogram` | 分层抽样方差公式与频率分布直方图百分位数（新高考） | 高三 | `senior_math_prob_ext` | 课内 |
| `p6_core_math_regression_chi2` | 线性回归方程、残差分析与独立性检验 χ² | 高三 | `senior_math_prob_ext` | 课内 |
| `p6_ext_math_linearity_expectation` | 数学期望的线性性 E(X+Y) = E(X) + E(Y)（无视独立性） | 高三 | `senior_math_prob_ext` | 拓展 |
| `p7_sm_17` | 全概率公式与贝叶斯公式（条件概率逆推） | 高三 | `senior_math_prob_ext` | 课内 |
| `p7_sm_18` | 二项分布、超几何分布与正态分布细节 | 高三 | `senior_math_prob_ext` | 课内 |
| `p7_sm_19` | 独立性检验（卡方 χ²）与线性回归残差 | 高三 | `senior_math_prob_ext` | 课内 |
| `p8_sm_21` | 概率递推（马尔可夫链）求第 n 次概率 | 高三 | `senior_math_prob_ext` | 拓展 |
| `uni_math_bayes_conditional` | 全概率公式与贝叶斯定理（条件概率逆向推理） | 高三 | `senior_math_prob_ext` | 拓展 |
| `math_g12_conic_homogenization_ext` | 圆锥曲线平移齐次化与极点极线（高三压轴拓展） | 高三 | `senior_math_seq_geo` | 竞赛 |
| `math_g12_inequality_proof_scaling` | 数列不等式放缩六大黄金模板（高三压轴拓展） | 高三 | `senior_math_seq_geo` | 竞赛 |
| `math_g12_stereometry_section_ext` | 立体几何截面作图三大公理与动点轨迹（高三拓展） | 高三 | `senior_math_seq_geo` | 拓展 |
| `p8_sm_19` | 圆锥曲线定点与定值问题“先猜后证/齐次化” | 高三 | `senior_math_seq_geo` | 拓展 |
| `p8_sm_20` | 立体几何动态最值（展开图/轨迹/二面角函数） | 高三 | `senior_math_seq_geo` | 拓展 |
| `math_g12_matrices_determinants_ext` | 二阶/三阶行列式与矩阵线性变换基础（强基拓展） | 高三 | `senior_math_trig_vec` | 竞赛 |
| `p7_sm_20` | 极坐标参数方程互化与三角函数参数几何意义 | 高三 | `senior_math_trig_vec` | 拓展 |
| `p8_sm_15` | 复数几何意义、共轭复数与模的运算性质 | 高三 | `senior_math_trig_vec` | 课内 |

</details>

<details>
<summary><strong>语文（<code>chinese</code>）— 150 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `chinese_g1_antonyms_quantifiers` | 小学核心量词搭配、近反义词与“的/地/得”精准用法 | 一年级 | `primary_chinese_core` | 课内 |
| `chinese_g1_pinyin_rules` | 汉语拼音声母、韵母、整体认读与标调规则 | 一年级 | `primary_chinese_core` | 课内 |
| `cn_p5_pinyin_rules` | 汉语拼音声韵调与拼写规则 | 一年级 | `primary_chinese_core` | 课内 |
| `chinese_g2_punctuation_sentences` | 常用标点符号用法与“把”字句/“被”字句互换 | 二年级 | `primary_chinese_core` | 课内 |
| `cn_p5_radicals_structure` | 汉字六书与偏旁部首查字法 | 二年级 | `primary_chinese_core` | 课内 |
| `chinese_g3_sick_sentences` | 小学至初中六大常见病句类型与修改符号 | 三年级 | `primary_chinese_core` | 课内 |
| `cn_p5_p_calligraphy_strokes` | 汉字笔顺规则与间架结构 | 三年级 | `primary_chinese_core` | 课内 |
| `cn_p5_punctuation_basic` | 小学常用标点符号规范用法 | 三年级 | `primary_chinese_core` | 课内 |
| `chinese_g4_descriptions` | 人物五大描写方法（外貌·语言·动作·神态·心理）与细节描写 | 四年级 | `primary_chinese_core` | 课内 |
| `chinese_g4_rhetoric_methods` | 小学必考八大修辞手法与作用模板 | 四年级 | `primary_chinese_core` | 课内 |
| `cn_p5_ba_bei_sentences` | “把”字句、“被”字句与反问句改写 | 四年级 | `primary_chinese_core` | 课内 |
| `cn_p5_narrative_six_elements` | 记叙文六要素与写人叙事结构 | 四年级 | `primary_chinese_core` | 课内 |
| `cn_p5_p_proverbs_xiehouyu` | 小学高频谚语、歇后语与名言警句 | 四年级 | `primary_chinese_core` | 课内 |
| `chinese_g5_conjunctions_complex` | 小学至初中八大复句关联词全表 | 五年级 | `primary_chinese_core` | 课内 |
| `cn_p5_direct_indirect_speech` | 直述句与转述句互换规律 | 五年级 | `primary_chinese_core` | 课内 |
| `cn_p5_ext_practical_writing_notices` | 应用文格式规范：通知·倡议书·请假条·感谢信 | 五年级 | `primary_chinese_core` | 课内 |
| `cn_p5_p_reading_summary` | 小学阅读理解段意概括与中心句定位 | 五年级 | `primary_chinese_core` | 课内 |
| `cn_p5_rhetoric_primary` | 小学八大修辞手法辨析与作用 | 五年级 | `primary_chinese_core` | 课内 |
| `chinese_g6_classical_intro` | 小升初文言文启蒙与高频古诗意象密码 | 六年级 | `primary_chinese_core` | 课内 |
| `chinese_g6_four_classics_poetry` | 中国古典四大名著核心常识与格律诗入门（含拓展） | 六年级 | `primary_chinese_core` | 拓展 |
| `cn_p5_idioms_allusions` | 小学高频成语分类与典故溯源 | 六年级 | `primary_chinese_core` | 课内 |
| `cn_p5_p_ancient_poems_seasons` | 小学必背古诗四季与节令专题 | 六年级 | `primary_chinese_core` | 课内 |
| `cn_p5_p_composition_opening` | 小学高分作文开头与结尾五法 | 六年级 | `primary_chinese_core` | 课内 |
| `cn_p5_p_synonyms_antonyms` | 近义词辨析五维法（词义轻重·范围·色彩·搭配·语体） | 六年级 | `primary_chinese_core` | 课内 |
| `chinese_g7_narrative_elements` | 记叙文六要素、叙事顺序与线索作用 | 七年级 | `junior_chinese_core` | 课内 |
| `cn_p5_ext_spoken_communication` | 中考口语交际：劝说·采访·辩论·开场白规范 | 七年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_01` | 七年级上册名著：《朝花夕拾》与《西游记》 | 七年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_02` | 七下名著：《骆驼祥子》与《海底两万里》 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_01` | 比喻、拟人、排比修辞作用答题模板 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_02` | 记叙文六要素与记叙顺序作用 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_03` | 人物描写五大方法及心理/细节描写作用 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_04` | 《论语》十二章核心文言实词与通假字 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_05` | 《世说新语》二则文言细节与敬谦辞 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_06` | 七年级古诗词鉴赏：借景抒情与思乡主题 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_07` | 词性识别：实词（名动形数代量）与虚词 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_08` | 短语结构五大类型（并列/偏正/动宾/后补/主谓） | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_09` | 《木兰诗》互文、对偶与详略安排 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_10` | 《陋室铭》《爱莲说》托物言志对比 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_11` | 名著导读：《朝花夕拾》与《西游记》高频考点 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_12` | 名著导读：《骆驼祥子》与《海底两万里》 | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_13` | 近义词辨析与“语境+搭配+感情色彩” | 七年级 | `junior_chinese_core` | 课内 |
| `p8_j7z_14` | 记叙文标题含义与开头/结尾段作用 | 七年级 | `junior_chinese_core` | 课内 |
| `chinese_g8_classical_pos_change` | 初中高频文言文词类活用四大类（名作动 · 使动 · 意动 · 名作状） | 八年级 | `junior_chinese_core` | 课内 |
| `chinese_g8_reading_templates` | 初中现代文阅读与文言高频虚词精要 | 八年级 | `junior_chinese_core` | 课内 |
| `cn_p5_ext_couplets_calligraphy` | 楹联撰写规则与汉字书法五体演变 | 八年级 | `junior_chinese_core` | 拓展 |
| `cn_p5_jr_character_analysis` | 现代文人物形象概括与塑造手法 | 八年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_classical_shici` | 初中高频文言实词一词多义精讲 | 八年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_expository_methods` | 说明文说明方法与语言准确性 | 八年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_expression_modes` | 五大表达方式与常见表现手法 | 八年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_poetry_genres` | 近体诗格律基础：绝句与律诗 | 八年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_poetry_imagery` | 初中常考古诗词意象与情感密码 | 八年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_title_meaning` | 记叙文/散文标题的含义与作用 | 八年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_04` | 记叙顺序细分：顺叙·倒叙·插叙·补叙 | 八年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_05` | 写作技巧细辨：伏笔·铺垫·照应·悬念·衬托 | 八年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_10` | 古诗词四大核心题材特征速览 | 八年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_11` | 散文多感官写景与动静结合手法 | 八年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_14` | 写作高分秘诀：选材“以小见大”与慢镜头描写 | 八年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_17` | 中考常用谦辞敬辞归类速查 | 八年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_18` | 新闻文体常识：导语·主体·背景·消息六要素 | 八年级 | `junior_chinese_core` | 课内 |
| `chinese_g9_argumentative_essay` | 议论文三要素（论点·论据·论证）与驳论文结构 | 九年级 | `junior_chinese_core` | 课内 |
| `chinese_g9_couplets_ext` | 对联平仄格律、词性相对与拟写技巧（课外拓展） | 九年级 | `junior_chinese_core` | 拓展 |
| `cn_p5_ext_classical_poets_styles` | 唐宋名家诗歌风格与代表作速查 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_argumentative_essay` | 议论文三要素与四大论证方法 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_classical_prose_tangsong` | 初中必背文言名篇主旨与名句精讲 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_classical_xuci` | 初中核心文言虚词：之·其·以·而·于·乃 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_noncontinuous_text` | 中考非连续性文本阅读与图文转换 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_novel_three_elements` | 小说三要素与人物/环境/情节作用 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_punctuation_advanced` | 中考标点符号进阶：破折号·引号·分号·书名号 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_sentence_structure` | 汉语单句主干提取与复句七大关系 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_six_ill_sentences` | 中考高考六大病句类型速诊法 | 九年级 | `junior_chinese_core` | 课内 |
| `cn_p5_jr_special_sentences` | 文言文四大特殊句式与翻译六字法 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_03` | 八九年级名著：《水浒传》《简·爱》《艾青诗选》 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_06` | 议论文开头引名言/摆事例/讲故事三重作用 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_07` | 初中高频文言通假字精汇 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_08` | 病句“语序不当”三大高频细类 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_09` | 病句“搭配不当”四大细类 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_12` | 中考微写作与仿写句子三对齐法则 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_13` | 记叙文长短句与整散句变换技巧 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_15` | 中考常考易错字形与多音字分类排查 | 九年级 | `junior_chinese_core` | 课内 |
| `p7_jc_cn_16` | 文言判断句与被动句细则辨析 | 九年级 | `junior_chinese_core` | 课内 |
| `chinese_g10_ancient_poetry_themes` | 高考古诗词七大题材主旨与情感密码速查 | 高一 | `senior_chinese_core` | 课内 |
| `chinese_g10_modern_reading_traps` | 高考语文信息类文本八大设误陷阱与文学类赏析框架 | 高一 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_classical_essays_arg` | 古代论说名篇结构精析：《劝学》《师说》《六国论》 | 高一 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_shijing_chuci` | 《诗经》赋比兴与《离骚》香草美人传统 | 高一 | `senior_chinese_core` | 拓展 |
| `cn_p5_sr_dramatic_conflict` | 戏剧文学阅读：戏剧冲突、台词与潜台词 | 高一 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_poetry_techniques` | 高考古诗词鉴赏四大维度与满分框架 | 高一 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_preqin_philosophers` | 先秦诸子散文思想对比（儒·道·墨·法） | 高一 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_word_class_conversion` | 文言文词类活用四大类型全解 | 高一 | `senior_chinese_core` | 课内 |
| `p7_sz_01` | 信息类文本阅读“偷换概念/无中生有/以偏概全” | 高一 | `senior_chinese_core` | 课内 |
| `p7_sz_02` | 文言文“意动/使动/名词作状语”精准识别 | 高一 | `senior_chinese_core` | 课内 |
| `p7_sz_03` | 文言特殊句式：判断/被动/宾语前置/定语后置 | 高一 | `senior_chinese_core` | 课内 |
| `p7_sz_04` | 古代文化常识：纪年、官职升降与避讳礼制 | 高一 | `senior_chinese_core` | 课内 |
| `p7_sz_05` | 古诗词鉴赏：“景情关系”六大手法辨析 | 高一 | `senior_chinese_core` | 课内 |
| `p7_sz_06` | 小说/散文“叙述视角与人称作用”模板 | 高一 | `senior_chinese_core` | 课内 |
| `p8_sz_01` | 《红楼梦》整本书阅读核心人物与结构线索 | 高一 | `senior_chinese_core` | 课内 |
| `p8_sz_02` | 《乡土中国》核心概念群（差序格局/熟人社会） | 高一 | `senior_chinese_core` | 课内 |
| `p8_sz_03` | 高考文言“高频虚词”18 词一词多义核心辨析（之/其/以/而） | 高一 | `senior_chinese_core` | 课内 |
| `p8_sz_04` | 古诗词“用典”与“意象”密码速查表 | 高一 | `senior_chinese_core` | 课内 |
| `chinese_g11_argument_essay_models` | 高考议论文四大高分结构（并列式 · 递进式 · 对照式 · 破立结合） | 高二 | `senior_chinese_core` | 课内 |
| `chinese_g11_classical_grammar` | 高考 18 个文言虚词与四大特殊句式 | 高二 | `senior_chinese_core` | 课内 |
| `chinese_g11_poetry_appreciation` | 古诗词鉴赏手法图谱与高考思辨议论文结构 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_ancient_book_reading` | 整本书阅读：《论语》《红楼梦》《呐喊》核心主题梳理 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_ci_cipai` | 词牌格律与小令、中调、长调体制 | 高二 | `senior_chinese_core` | 拓展 |
| `cn_p5_ext_parallelism_antithesis` | 对偶与排比在高考作文中的提分运用 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_ancient_culture` | 高考古代文化常识高频体系 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_classical_18_xuci` | 高考18个文言虚词核心用法总览 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_language_style` | 散文与诗歌常见语言风格术语精准辨析 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_literary_history_preqin_han` | 中国古代文学史脉络：先秦至魏晋南北朝 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_literary_history_tang_song` | 唐诗宋词流派与代表作家全谱 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_modern_literature` | 中国现当代文学核心作家与流派 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_prose_reading` | 高考散文阅读“形散神聚”与赏析模板 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_rhetoric_advanced` | 高考高频修辞进阶：借代·比拟·通感·双关·互文 | 高二 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_shiji_biographies` | 《史记》人物传记写法与“互见法” | 高二 | `senior_chinese_core` | 课内 |
| `p7_sz_07` | 病句修改：六大高频错误“提取主干+查搭配” | 高二 | `senior_chinese_core` | 课内 |
| `p7_sz_08` | 成语辨析：望文生义、对象误用、褒贬颠倒 | 高二 | `senior_chinese_core` | 课内 |
| `p7_sz_09` | 逻辑推理：充足/必要条件与三段论谬误 | 高二 | `senior_chinese_core` | 课内 |
| `p7_sz_10` | 标点符号：破折号、冒号、引号与分号细则 | 高二 | `senior_chinese_core` | 课内 |
| `p7_sz_11` | 补写句子与语句衔接六大原则 | 高二 | `senior_chinese_core` | 课内 |
| `p8_sz_05` | 现代文论述“论证方法与论证结构”规范作答 | 高二 | `senior_chinese_core` | 课内 |
| `p8_sz_06` | 古代文学常识：先秦至明清核心文体与流派 | 高二 | `senior_chinese_core` | 课内 |
| `p8_sz_07` | 《论语》《孟子》《庄子》思想对比与高频金句 | 高二 | `senior_chinese_core` | 课内 |
| `p8_sz_08` | 语言运用：修辞效果分析（比喻/借代/通感/顶真） | 高二 | `senior_chinese_core` | 课内 |
| `p8_sz_09` | 语言运用：“原句 vs 改句”表达效果比较模板 | 高二 | `senior_chinese_core` | 课内 |
| `uni_cn_philology_etymology` | 训诂学与古文字学入门：以形索义与因声求义（破译文言生词） | 高二 | `senior_chinese_core` | 拓展 |
| `chinese_g12_cultural_commonsense` | 高考语文高频古代文化常识分类精要（科举·历法·称谓·礼制） | 高三 | `senior_chinese_core` | 课内 |
| `chinese_g12_novel_prose_framework` | 高考文学类文本（小说·散文）高频作用题答题公式 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_argument_rebuttal` | 议论文“驳立结合”与让步段高分写法 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_idiom_misuse_gaokao` | 高考高频易错成语30例分类排雷 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_punctuation_dash_colon` | 新高考标点表达效果赏析（逗号·引号·破折号·省略号） | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_ext_text_cohesion` | 高考语句复位与排序六大秒杀法则 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_argument_essay_structure` | 高考议论文高分结构：并列式·层进式·对比式 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_classical_novels` | 中国古典四大名著与元曲/现代文学常识 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_classical_poetry_comparison` | 高考古诗词比较鉴赏五大设问角度 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_classical_translation_context` | 高考文言文断句与实词推断五大法 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_foreign_literature` | 高中课标外国文学名家与流派 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_info_text_reading` | 新高考信息类文本阅读九大设错陷阱 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_logic_fallacies` | 高考逻辑推断与语言表达得体/连贯 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_narrative_perspective` | 小说叙述视角与叙述人称的艺术效果 | 高三 | `senior_chinese_core` | 课内 |
| `cn_p5_sr_sentence_compression` | 高考压缩语段：新闻标题·一句话新闻·下定义 | 高三 | `senior_chinese_core` | 课内 |
| `p7_sz_12` | 新高考议论文“思辨二元关系”立意模板 | 高三 | `senior_chinese_core` | 课内 |
| `p7_sz_13` | 文言文断句“标志词+对称结构+人名地名”法 | 高三 | `senior_chinese_core` | 课内 |
| `p7_sz_14` | 高考文言实词推断五大绝招 | 高三 | `senior_chinese_core` | 课内 |
| `p7_sz_15` | 名篇名句“理解性默写”高频易错字清单 | 高三 | `senior_chinese_core` | 课内 |
| `p7_sz_16` | 文学类阅读“环境描写与留白/标题”作用公式 | 高三 | `senior_chinese_core` | 课内 |
| `p8_sz_10` | 新高考任务驱动型作文：拟题、开头与结尾技巧 | 高三 | `senior_chinese_core` | 课内 |
| `p8_sz_11` | 散文“语言特色与风格”赏析六维度 | 高三 | `senior_chinese_core` | 课内 |
| `p8_sz_12` | 古诗比较鉴赏（两首诗同题材异情/同情异法） | 高三 | `senior_chinese_core` | 课内 |
| `p8_sz_13` | 压缩语段：新闻标题/一句话新闻/下定义 | 高三 | `senior_chinese_core` | 课内 |
| `p8_sz_14` | 高考文言主观简答题：多点概括+忠于文本 | 高三 | `senior_chinese_core` | 课内 |
| `uni_cn_narratology` | 叙事学核心工具：聚焦视角、叙事时间与“空白/召唤结构” | 高三 | `senior_chinese_core` | 拓展 |

</details>

<details>
<summary><strong>英语（<code>english</code>）— 122 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `english_g1_phonics_basics` | 26 字母分类与自然拼读（Phonics）核心规律 | 一年级 | `primary_english_core` | 课内 |
| `english_g2_be_verb_rules` | Be 动词 (am / is / are) 与指示代词 this/that/these/those | 二年级 | `primary_english_core` | 课内 |
| `en_p5_be_verb_pronouns` | Be 动词 (am/is/are) 与人称/物主代词全表 | 三年级 | `primary_english_core` | 课内 |
| `en_p5_phonics_vowels` | 英语自然拼读：五大元音字母长短音与开闭音节 | 三年级 | `primary_english_core` | 课内 |
| `english_g3_freq_adverbs` | 英语频度副词位置与一般现在时三单/现在分词变形全表 | 三年级 | `primary_english_core` | 课内 |
| `english_g3_nouns_articles` | 英语名词单复数变式与冠词 a / an / the | 三年级 | `primary_english_core` | 课内 |
| `en_p5_noun_plurals` | 可数名词复数变化与不可数名词量化 | 四年级 | `primary_english_core` | 课内 |
| `en_p5_prepositions_time_place` | 时间介词 in / on / at 与方位介词辨析 | 四年级 | `primary_english_core` | 课内 |
| `english_g4_numbers_ordinals` | 英语基数词、序数词变式与日期/时刻表达 | 四年级 | `primary_english_core` | 课内 |
| `english_g4_pronouns_table` | 英语人称代词、物主代词与反身代词全景表 | 四年级 | `primary_english_core` | 课内 |
| `en_p5_present_continuous` | 现在进行时与动词 -ing 分词变化规则 | 五年级 | `primary_english_core` | 课内 |
| `en_p5_simple_future` | 一般将来时：will vs be going to | 五年级 | `primary_english_core` | 课内 |
| `english_g5_four_basic_tenses` | 小学英语四大基础时态全景 | 五年级 | `primary_english_core` | 课内 |
| `english_g5_prepositions_wh` | 英语时间/方位介词 in / on / at 与特殊疑问词全家桶 | 五年级 | `primary_english_core` | 课内 |
| `en_p5_comparative_superlative` | 形容词/副词比较级与最高级规则及句型 | 六年级 | `primary_english_core` | 课内 |
| `en_p5_modal_verbs_basic` | 情态动词基础：can / may / must / should / need | 六年级 | `primary_english_core` | 课内 |
| `en_p5_simple_past` | 一般过去时与动词过去式变化规律 | 六年级 | `primary_english_core` | 课内 |
| `en_p5_wh_questions` | 特殊疑问词家族与“How + 形容词/副词”辨析 | 六年级 | `primary_english_core` | 课内 |
| `english_g6_there_be_modals` | There be 句型就近原则、情态动词与感叹句 What/How | 六年级 | `primary_english_core` | 课内 |
| `en_p5_ext_five_sentence_patterns` | 英语五大基本句型（长难句拆解的总根基） | 七年级 | `junior_english_core` | 课内 |
| `en_p5_jr_articles_a_an_the` | 冠词 a / an / the 与零冠词核心规则 | 七年级 | `junior_english_core` | 课内 |
| `en_p5_jr_exclamatory_sentences` | 感叹句 What 与 How 秒杀判定法 | 七年级 | `junior_english_core` | 课内 |
| `english_g7_subject_verb_agree` | 英语主谓一致三大黄金原则（语法·意义·就近） | 七年级 | `junior_english_core` | 课内 |
| `p7_je_01` | 名词所有格 's、of 与双重所有格 | 七年级 | `junior_english_core` | 课内 |
| `p7_je_02` | There be 句型与 have/has 区别及就近原则 | 七年级 | `junior_english_core` | 课内 |
| `p7_je_03` | 英语基数词、序数词、分数与小数表达 | 七年级 | `junior_english_core` | 课内 |
| `p7_je_04` | 指示代词与反身代词高频固定搭配 | 七年级 | `junior_english_core` | 课内 |
| `p7_je_13` | 频度副词位置规律与疑问词辨析 | 七年级 | `junior_english_core` | 课内 |
| `p8_j7e_01` | 一般现在时三单动词变化与频度副词位置 | 七年级 | `junior_english_core` | 课内 |
| `p8_j7e_02` | 可数 vs 不可数名词修饰词与量词搭配 | 七年级 | `junior_english_core` | 课内 |
| `p8_j7e_03` | There be 句型“就近原则”与 have/has 辨析 | 七年级 | `junior_english_core` | 课内 |
| `p8_j7e_04` | 现在进行时 vs 一般现在时及无进行时动词 | 七年级 | `junior_english_core` | 课内 |
| `p8_j7e_05` | 一般过去时规则变化与高频不规则动词表 | 七年级 | `junior_english_core` | 课内 |
| `p8_j7e_06` | 介词 in/on/at 时间与地点精准搭配 | 七年级 | `junior_english_core` | 课内 |
| `en_p5_ext_linking_verbs` | 英语五大类系动词与主系表结构 | 八年级 | `junior_english_core` | 课内 |
| `en_p5_jr_adverbial_clauses` | 九大状语从句与“主将从现”黄金法则 | 八年级 | `junior_english_core` | 课内 |
| `en_p5_jr_infinitive_gerund` | 动词不定式 (to do) 与动名词 (doing) 高频搭配 | 八年级 | `junior_english_core` | 课内 |
| `en_p5_jr_other_another` | 不定代词辨析：other / the other / others / the others / another | 八年级 | `junior_english_core` | 课内 |
| `en_p5_jr_present_perfect` | 现在完成时核心用法与延续性动词转换 | 八年级 | `junior_english_core` | 课内 |
| `english_g8_eight_tenses` | 初中英语八大核心时态与完成时变式 | 八年级 | `junior_english_core` | 课内 |
| `english_g8_tag_questions` | 反意疑问句“前肯后否、前否后肯”与高频特例 | 八年级 | `junior_english_core` | 课内 |
| `p7_je_05` | 祈使句与反意疑问句三大规则 | 八年级 | `junior_english_core` | 课内 |
| `p7_je_06` | 过去进行时与 when / while 黄金搭配 | 八年级 | `junior_english_core` | 课内 |
| `p7_je_07` | 形容词副词同级比较：as...as 与 not as/so...as | 八年级 | `junior_english_core` | 课内 |
| `p7_je_08` | 不定代词：few/a few/little/a little & some/any | 八年级 | `junior_english_core` | 课内 |
| `p7_je_09` | 双宾语动词介词搭配：to vs for | 八年级 | `junior_english_core` | 课内 |
| `en_p5_ext_high_freq_confusable_words` | 中高考高频易混词精辨（rise/raise · lie/lay · borrow/lend · spend/cost/take/pay） | 九年级 | `junior_english_core` | 课内 |
| `en_p5_ext_listening_skills` | 中高考英语听力高分策略：预读·转折·同义转换·数字计算 | 九年级 | `junior_english_core` | 课内 |
| `en_p5_jr_attributive_basic` | 定语从句入门：that / which / who / whose 选择规则 | 九年级 | `junior_english_core` | 课内 |
| `en_p5_jr_object_clause` | 宾语从句三要素：引导词·陈述语序·时态呼应 | 九年级 | `junior_english_core` | 课内 |
| `en_p5_jr_passive_voice` | 被动语态全时态构成与无被动动词 | 九年级 | `junior_english_core` | 课内 |
| `en_p5_jr_subject_verb_agreement` | 初中主谓一致三大原则：语法·意义·就近 | 九年级 | `junior_english_core` | 课内 |
| `english_g9_comparatives_adjectives` | 英语形容词/副词比较级最高级与高频句型变式 | 九年级 | `junior_english_core` | 课内 |
| `english_g9_infinitive_gerund` | 初中高频动词接 to do 与 doing 语义对比表 | 九年级 | `junior_english_core` | 课内 |
| `english_g9_passive_voice` | 被动语态全时态变式与三大从句精讲 | 九年级 | `junior_english_core` | 课内 |
| `p7_je_10` | 过去完成时与宾语从句时态呼应实战 | 九年级 | `junior_english_core` | 课内 |
| `p7_je_11` | 定语从句关系副词 where / when / why | 九年级 | `junior_english_core` | 课内 |
| `p7_je_12` | 中考常考介词与名词/形容词黄金搭配 | 九年级 | `junior_english_core` | 课内 |
| `p7_je_14` | 中考书面表达常见句式升级替换库 | 九年级 | `junior_english_core` | 课内 |
| `p7_je_15` | 中考完形填空“情感线 + 逻辑复现”双轨法 | 九年级 | `junior_english_core` | 课内 |
| `en_p5_ext_emphatic_negation_part` | 英语部分否定与全部否定精准辨析 | 高一 | `senior_english_core` | 课内 |
| `en_p5_ext_it_usages` | 英语代词 it 的六大核心语法功能全解 | 高一 | `senior_english_core` | 课内 |
| `en_p5_sr_nonfinite_participles` | 高考非谓语动词全景：to do / doing / done 三步解题法 | 高一 | `senior_english_core` | 课内 |
| `en_p5_sr_nonrestrictive_attributive` | 非限制性定语从句：which vs as 全面对比 | 高一 | `senior_english_core` | 课内 |
| `en_p5_sr_tense_panorama` | 高中英语核心时态进阶：过去完成时与将来进行时 | 高一 | `senior_english_core` | 课内 |
| `en_p5_sr_word_formation` | 高考英语构词法与词性转换规律（语法填空核心） | 高一 | `senior_english_core` | 课内 |
| `english_g10_attributive_preposition` | “介词 + which / whom”定语从句选介词三大依据 | 高一 | `senior_english_core` | 课内 |
| `english_g10_prepositional_phrases` | 高考英语高频介词短语与动词短语辨析（in/out/up/off/over） | 高一 | `senior_english_core` | 课内 |
| `p7_se_01` | 定语从句：that vs which 与介词+关系代词 | 高一 | `senior_english_core` | 课内 |
| `p7_se_02` | 名词性从句：what vs that 与 whether vs if | 高一 | `senior_english_core` | 课内 |
| `p7_se_03` | 非谓语动词：doing / done / to do 逻辑主语判定 | 高一 | `senior_english_core` | 课内 |
| `p7_se_04` | 三大状语从句：时间/让步/结果连词陷阱 | 高一 | `senior_english_core` | 课内 |
| `p7_se_05` | 强调句 It is/was…that… 与主语从句区分 | 高一 | `senior_english_core` | 课内 |
| `p7_se_06` | 时态辨析：现在完成时 vs 一般过去时 vs 过去完成 | 高一 | `senior_english_core` | 课内 |
| `p8_se_01` | 定语从句：whose 用法与非限制性 which vs as | 高一 | `senior_english_core` | 课内 |
| `p8_se_02` | 情态动词表推测（must / can't / may / might）与过去推测 | 高一 | `senior_english_core` | 课内 |
| `p8_se_03` | 动词不定式作主语/宾语/表语与省 to 的情形 | 高一 | `senior_english_core` | 课内 |
| `p8_se_04` | 高频词义辨析：rise/raise, lie/lay, affect/effect | 高一 | `senior_english_core` | 课内 |
| `en_p5_ext_comparison_multiples` | 英语倍数表达三大标准句型（读写高频） | 高二 | `senior_english_core` | 课内 |
| `en_p5_ext_connectors_discourse` | 英语语篇逻辑衔接词全景（写作与阅读双杀） | 高二 | `senior_english_core` | 课内 |
| `en_p5_ext_ellipsis_substitution` | 英语省略句与替代词（one / that / those / it）辨析 | 高二 | `senior_english_core` | 课内 |
| `en_p5_ext_modal_perfect` | 情态动词 + have done 对过去的推测与虚拟责备 | 高二 | `senior_english_core` | 课内 |
| `en_p5_ext_phrasal_verbs_core` | 高考高频核心动词短语矩阵：turn / take / put / get / break | 高二 | `senior_english_core` | 课内 |
| `en_p5_ext_subjunctive_wish_asif` | wish / if only / as if / It is high time 虚拟语气速查 | 高二 | `senior_english_core` | 课内 |
| `en_p5_sr_inversion_emphasis` | 英语倒装句与强调句 (It is...that...) 全解 | 高二 | `senior_english_core` | 课内 |
| `en_p5_sr_noun_clauses` | 名词性从句全解：主语·宾语·表语·同位语从句 | 高二 | `senior_english_core` | 课内 |
| `en_p5_sr_subjunctive_mood` | 虚拟语气全系：if 条件句与 suggest/wish/would rather | 高二 | `senior_english_core` | 课内 |
| `en_p5_sr_with_absolute` | with 复合结构与独立主格结构（写作高级句型） | 高二 | `senior_english_core` | 课内 |
| `english_g11_continuation_writing` | 高考英语读后续写升格句型库（动作链 · 情绪 · 环境烘托） | 高二 | `senior_english_core` | 拓展 |
| `english_g11_inversion_rules` | 高中英语全部倒装与部分倒装全清单 | 高二 | `senior_english_core` | 课内 |
| `english_g11_modal_deduction` | 英语情态动词表推测与“本该/本不必”虚拟变式 | 高二 | `senior_english_core` | 课内 |
| `english_g11_non_finite_verbs` | 非谓语动词全解（to do / doing / done） | 高二 | `senior_english_core` | 课内 |
| `english_g11_subjunctive_mood` | 虚拟语气三时态变式、倒装与强调句 | 高二 | `senior_english_core` | 课内 |
| `p7_se_07` | 虚拟语气：if 条件句与 wish / 坚持建议命令动词 | 高二 | `senior_english_core` | 课内 |
| `p7_se_08` | 倒装句：部分倒装与完全倒装触发词清单 | 高二 | `senior_english_core` | 课内 |
| `p7_se_09` | 独立主格结构与 with 复合结构 | 高二 | `senior_english_core` | 拓展 |
| `p7_se_10` | 主谓一致：就近原则、就远原则与集体名词 | 高二 | `senior_english_core` | 课内 |
| `p8_se_05` | 构词法：语法填空高频词性转换后缀清单 | 高二 | `senior_english_core` | 课内 |
| `p8_se_06` | 被动语态主动表被动（sell well / be worth doing） | 高二 | `senior_english_core` | 课内 |
| `p8_se_07` | 省略与替代：one / it / that / those 精准区分 | 高二 | `senior_english_core` | 课内 |
| `p8_se_08` | 高频介词短语与固定动词搭配 15 组 | 高二 | `senior_english_core` | 课内 |
| `en_p5_ext_grammar_filling_pipeline` | 高考语法填空“有提示词 vs 无提示词”十秒决策树 | 高三 | `senior_english_core` | 课内 |
| `en_p5_sr_applied_writing` | 高考应用文高分框架：建议信·邀请信·演讲稿·报道 | 高三 | `senior_english_core` | 课内 |
| `en_p5_sr_cloze_seven_five` | 高考完形填空与七选五语篇逻辑解锁 | 高三 | `senior_english_core` | 课内 |
| `en_p5_sr_continuation_writing` | 新高考英语读后续写“五维升华”高分框架 | 高三 | `senior_english_core` | 课内 |
| `en_p5_sr_reading_strategies` | 高考英语阅读理解四大题型破题法 | 高三 | `senior_english_core` | 课内 |
| `english_g12_long_sentence_syntax` | 高考学术阅读长难句“去枝叶、抓主干”四步拆解法（拓展） | 高三 | `senior_english_core` | 拓展 |
| `english_g12_three_clauses_mastery` | 高中英语三大从句高阶辨析（名词性 · 定语 · 状语从句） | 高三 | `senior_english_core` | 课内 |
| `p7_se_11` | 语法填空“无提示词”四大填词顺位 | 高三 | `senior_english_core` | 课内 |
| `p7_se_12` | 阅读理解七选五“代词指代+逻辑路标+同词复现” | 高三 | `senior_english_core` | 课内 |
| `p7_se_13` | 完形填空“情感线+复现词+熟词生义” | 高三 | `senior_english_core` | 课内 |
| `p7_se_14` | 读后续写“微表情+动作链+主题升华”高分句式 | 高三 | `senior_english_core` | 课内 |
| `p7_se_15` | 应用文写作：告知/建议/邀请/求助信框架 | 高三 | `senior_english_core` | 课内 |
| `p7_se_16` | 长难句拆解：抓主谓宾、括号去修饰三步法 | 高三 | `senior_english_core` | 课内 |
| `p8_se_09` | 阅读理解“主旨大意/标题选择”三排除法 | 高三 | `senior_english_core` | 课内 |
| `p8_se_10` | 阅读理解“推理判断题”严禁过度推断 | 高三 | `senior_english_core` | 课内 |
| `p8_se_11` | 阅读理解“词义猜测题”四线索破译生词 | 高三 | `senior_english_core` | 课内 |
| `p8_se_12` | 语法填空“有提示词”三大分类决策树 | 高三 | `senior_english_core` | 课内 |
| `p8_se_13` | 读后续写：环境烘托与主题收尾“双语金句库” | 高三 | `senior_english_core` | 课内 |
| `p8_se_14` | 书面表达：书信/通知/演讲稿/报道四大文体差异 | 高三 | `senior_english_core` | 课内 |
| `uni_en_discourse_cohesion` | 语篇衔接理论（Halliday & Hasan）与英语七选五/阅读降维 | 高三 | `senior_english_core` | 拓展 |
| `uni_en_pragmatics_implicature` | 语用学与会话含义（Grice 合作原则）破解听力与阅读言外之意 | 高三 | `senior_english_core` | 拓展 |

</details>

<details>
<summary><strong>物理（<code>physics</code>）— 154 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `p7_jp_04` | 光的反射、折射作图与“三线共面”规范 | 八年级 | `junior_phys_em` | 课内 |
| `p7_jp_05` | 凸透镜动态规律：“物近像远像变大” | 八年级 | `junior_phys_em` | 课内 |
| `phys_g8_convex_lens_lab` | 凸透镜成像动态实验与近视/远视眼矫正 | 八年级 | `junior_phys_em` | 课内 |
| `phys_g8_optics_lens` | 光的折射定律与凸透镜成像规律 | 八年级 | `junior_phys_em` | 课内 |
| `phys_g8_plane_mirror` | 光的反射定律与平面镜成像规律（含图解） | 八年级 | `junior_phys_em` | 课内 |
| `p7_jp_01` | 刻度尺估读规则与停表读数技巧 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_02` | 声波三大特性波形图精准判读 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_03` | 物态变化六过程吸放热与晶体熔化曲线 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_06` | 天平与量筒测密度误差分析 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_07` | 弹力、胡克定律与弹簧测力计读数陷阱 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_08` | 二力平衡 vs 相互作用力四维辨析 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_09` | 液体压强 p=ρgh 与非柱形容器压力比较 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_10` | 连通器原理与帕斯卡液压机 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_11` | 浮力三大计算方法与密度计原理 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_12` | 滑轮组绕线“奇动偶定”与绳端距离 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_13` | 做功两必要条件与功率 P=Fv | 八年级 | `junior_phys_mechanics` | 课内 |
| `p8_j8p_01` | 凸透镜成像动态规律与照相机/投影仪/放大镜 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p8_j8p_02` | 密度测量（天平+量筒）顺序引起的偏大/偏小误差 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p8_j8p_03` | 平衡力 vs 相互作用力（四同三反辨析） | 八年级 | `junior_phys_mechanics` | 课内 |
| `p8_j8p_04` | 液体压强 p=ρgh 与固/液压力计算顺序 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p8_j8p_05` | 浮力三态（漂浮/悬浮/沉底）与阿基米德推论 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p8_j8p_06` | 滑轮组机械效率与影响因素（竖直/水平） | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_atm_bernoulli` | 大气压强、托里拆利实验与流体压强流速关系 | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_buoyancy_sink_float` | 物体浮沉条件（重力 vs 浮力 · 密度判别）与密度计 | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_heat_specific_capacity` | 比热容、热值与热机效率计算 | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_inertia_friction` | 牛顿第一定律（惯性）、二力平衡与摩擦力方向 | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_lever_efficiency` | 杠杆平衡条件、滑轮组与机械效率 | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_pascal_communicating` | 连通器原理与帕斯卡液压机放大力公式（含图解） | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_sound_echo_calc` | 回声测距公式与噪声控制三途径 | 八年级 | `junior_phys_mechanics` | 课内 |
| `phys_g8_velocity_density` | 速度、密度与压强浮力核心公式族 | 八年级 | `junior_phys_mechanics` | 课内 |
| `p7_jp_15` | 串并联电路故障诊断（短路 vs 断路） | 九年级 | `junior_phys_em` | 课内 |
| `p7_jp_16` | 伏安法测电阻 vs 测小灯泡电功率 | 九年级 | `junior_phys_em` | 课内 |
| `p7_jp_17` | 电功与焦耳热：非纯电阻电路公式禁区 | 九年级 | `junior_phys_em` | 课内 |
| `p7_jp_18` | 家庭电路安全用电、三孔插座与测电笔 | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_01` | 比热容实验与热量公式 Q=cmΔt 细节 | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_02` | 热机四冲程判断与效率计算公式 | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_03` | 串并联电路故障诊断（断路 vs 短路） | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_04` | 动态电路分析（滑动变阻器滑片移动） | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_05` | 额定功率 vs 实际功率与灯泡串并联亮度 | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_06` | 家庭电路安全用电、试电笔与跳闸原因 | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_07` | 三大电磁实验对比（奥斯特/电动机/发电机） | 九年级 | `junior_phys_em` | 课内 |
| `p8_j9p_08` | 焦耳定律与非纯电阻用电器（电动机）计算 | 九年级 | `junior_phys_em` | 课内 |
| `phys_g9_electromagnetism` | 电生磁、安培定则与电磁感应（电动机 vs 发电机） | 九年级 | `junior_phys_em` | 课内 |
| `phys_g9_energy_nuclear` | 能源分类（可再生/不可再生）与核裂变/核聚变 | 九年级 | `junior_phys_em` | 课内 |
| `phys_g9_home_circuit` | 家庭电路组成、安全用电与短路/过载保护 | 九年级 | `junior_phys_em` | 课内 |
| `phys_g9_joule_series_parallel` | 焦耳定律串并联电热比例与档位电路分析 | 九年级 | `junior_phys_em` | 课内 |
| `phys_g9_ohms_power` | 欧姆定律、电功率与焦耳定律 | 九年级 | `junior_phys_em` | 课内 |
| `p7_jp_14` | 内能、热量与温度三者关系辨析 | 九年级 | `junior_phys_mechanics` | 课内 |
| `phys_g9_internal_energy_work` | 内能、热量、温度三者辨析与改变内能两途径 | 九年级 | `junior_phys_mechanics` | 课内 |
| `p6_core_phys_block_plank` | 板块模型：临界滑动条件与相对运动方程 | 高一 | `senior_phys_energy_mom` | 课内 |
| `p6_core_phys_vehicle_start` | 机车启动两种方式：恒定功率与恒定加速度 | 高一 | `senior_phys_energy_mom` | 课内 |
| `p6_ext_phys_bernoulli` | 伯努利方程与飞机升力、文丘里管及虹吸现象 | 高一 | `senior_phys_energy_mom` | 拓展 |
| `p8_sp_04` | 天体运动：黄金代换、同步卫星与变轨分析 | 高一 | `senior_phys_energy_mom` | 课内 |
| `p8_sp_05` | 机车启动两种模式（恒定功率 vs 恒定加速度） | 高一 | `senior_phys_energy_mom` | 课内 |
| `p8_sp_06` | 功能关系与机械能守恒判定陷阱 | 高一 | `senior_phys_energy_mom` | 课内 |
| `phys_g10_friction_heat_conveyor` | 功能关系、一对滑动摩擦力生热与传送带/板块模型 | 高一 | `senior_phys_energy_mom` | 课内 |
| `phys_g10_vehicle_startup` | 机车启动两种方式（恒定功率 vs 恒定加速度）（含图解） | 高一 | `senior_phys_energy_mom` | 课内 |
| `phys_g10_work_energy` | 动能定理、机械能守恒与动量守恒弹性碰撞 | 高一 | `senior_phys_energy_mom` | 课内 |
| `p6_core_phys_conveyor_belt` | 传送带模型：水平与倾斜受力分析及划痕计算 | 高一 | `senior_phys_mechanics` | 课内 |
| `p6_core_phys_dynamic_equilibrium` | 共点力动态平衡：矢量三角形·相似三角形·拉密定理 | 高一 | `senior_phys_mechanics` | 课内 |
| `p6_core_phys_freefall_vertical` | 自由落体与竖直上抛运动对称性 | 高一 | `senior_phys_mechanics` | 课内 |
| `p6_core_phys_motion_graphs` | 运动学图像全解：x-t、v-t 与 a-t 图 | 高一 | `senior_phys_mechanics` | 课内 |
| `p6_ext_phys_dimensional` | 量纲分析法（物理选择题 3 秒秒排错选项神器） | 高一 | `senior_phys_mechanics` | 拓展 |
| `p7_sp_01` | 纸带处理：逐差法求加速度与瞬时速度计算 | 高一 | `senior_phys_mechanics` | 课内 |
| `p7_sp_02` | 追及相遇问题：速度相等临界与 x-t/v-t 图像 | 高一 | `senior_phys_mechanics` | 课内 |
| `p7_sp_03` | 整体法与隔离法及内力公式（连接体） | 高一 | `senior_phys_mechanics` | 课内 |
| `p7_sp_04` | 传送带模型：共速转折与划痕相对位移 | 高一 | `senior_phys_mechanics` | 拓展 |
| `p7_sp_05` | 平抛运动推论：速度偏角与位移偏角二倍正切 | 高一 | `senior_phys_mechanics` | 课内 |
| `p7_sp_06` | 竖直圆周运动临界：轻绳 vs 轻杆/管道 | 高一 | `senior_phys_mechanics` | 课内 |
| `p8_sp_01` | 受力分析三力平衡：动态三角形与相似三角形 | 高一 | `senior_phys_mechanics` | 课内 |
| `p8_sp_02` | 探究牛顿第二定律（a-F 与 a-1/m）实验误差 | 高一 | `senior_phys_mechanics` | 课内 |
| `p8_sp_03` | 斜面/板块模型（叠放滑块相对滑动临界） | 高一 | `senior_phys_mechanics` | 拓展 |
| `p8_sp_07` | 曲线运动“小船渡河”与“绳/杆端关联速度” | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_circular_critical` | 竖直平面圆周运动最高点绳/轨道模型 vs 轻杆/管道模型临界条件 | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_force_parallelogram` | 力的合成与分解（平行四边形定则与动态平衡） | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_hookes_springs` | 胡克定律与弹簧串并联等效劲度系数（含图解） | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_kinematics_uniform` | 匀变速直线运动五大公式与推论全集 | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_newton_laws` | 牛顿三大定律、连接体与超重失重 | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_projectile_circular` | 平抛运动、圆周运动与万有引力天体模型 | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_relative_motion_boat` | 小船渡河与绳/杆末端速度分解（关联速度模型） | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_satellite_transfer` | 人造卫星变轨（霍曼转移）与同步卫星参数（含力场动画） | 高一 | `senior_phys_mechanics` | 课内 |
| `phys_g10_static_dynamic_friction` | 静摩擦力突变临界分析与自锁现象（拓展） | 高一 | `senior_phys_mechanics` | 拓展 |
| `uni_phys_angular_momentum` | 角动量守恒与开普勒第二定律（天体/变轨速算） | 高一 | `senior_phys_mechanics` | 拓展 |
| `uni_phys_inertial_force` | 非惯性参考系与惯性力（斜面/加速车厢/离心力） | 高一 | `senior_phys_mechanics` | 拓展 |
| `uni_phys_virtual_work` | 虚功原理（静力学滑轮/连杆/斜面系统秒杀） | 高一 | `senior_phys_mechanics` | 拓展 |
| `p6_core_phys_capacitor_dynamic` | 平行板电容器两类动态分析 | 高二 | `senior_phys_em` | 课内 |
| `p6_core_phys_light_interference` | 双缝干涉条纹间距与薄膜干涉 | 高二 | `senior_phys_em` | 课内 |
| `p6_ext_phys_equiv_gravity` | 等效重力场与单摆/圆周最高点通杀法 | 高二 | `senior_phys_em` | 拓展 |
| `p6_ext_phys_fiber_mirage` | 梯度折射率、光纤数值孔径与海市蜃楼成因 | 高二 | `senior_phys_em` | 拓展 |
| `p7_sp_07` | 带电粒子在匀强磁场中圆周运动“定圆心找半径” | 高二 | `senior_phys_em` | 课内 |
| `p7_sp_08` | 速度选择器、回旋加速器与霍尔效应 | 高二 | `senior_phys_em` | 课内 |
| `p7_sp_09` | 电磁感应双杆模型：等距/不等距与动量守恒 | 高二 | `senior_phys_em` | 拓展 |
| `p7_sp_10` | 交流电四值使用规范（瞬时/最大/有效/平均） | 高二 | `senior_phys_em` | 课内 |
| `p7_sp_11` | 电学实验：分压/限流接法与内外接法口诀 | 高二 | `senior_phys_em` | 课内 |
| `p8_sp_08` | 静电平衡导体、等势面与电场线三大图像 | 高二 | `senior_phys_em` | 课内 |
| `p8_sp_09` | 平行板电容器动态分析（连电源 vs 断电源） | 高二 | `senior_phys_em` | 课内 |
| `p8_sp_10` | 带电粒子在匀强电场中类平抛与示波器偏转 | 高二 | `senior_phys_em` | 课内 |
| `p8_sp_11` | 闭合电路动态分析“串反并同”与电源输出功率 | 高二 | `senior_phys_em` | 课内 |
| `p8_sp_12` | 电磁感应单棒切割（接电阻/电容/电源）对比 | 高二 | `senior_phys_em` | 拓展 |
| `p8_sp_13` | 自感（断电闪亮条件）与涡流/电磁阻尼 | 高二 | `senior_phys_em` | 课内 |
| `p8_sp_14` | 理想变压器原副线圈含电阻/多副线圈计算 | 高二 | `senior_phys_em` | 拓展 |
| `p8_sp_15` | 远距离输电损耗公式与变压器级联分析 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_ac_power_transmission` | 交变电流四值（瞬时·最大·有效·平均）与远距离输电 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_ampere_wire_interaction` | 安培力 F = BIL 与两平行通电导线相互作用 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_closed_circuit_ohm` | 静电场、闭合电路欧姆定律与最大输出功率 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_electric_deflection` | 带电粒子在匀强电场中的加速与类平抛偏转 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_electric_potential_lines` | 静电场电场线、等势面与电势能变化规律（含图解） | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_em_induction` | 洛伦兹力带电粒子偏转与法拉第电磁感应 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_hall_electromagnetic_flow` | 电磁流量计、磁流体发电机与霍尔效应统一模型 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_magnetic_deflection_lab` | 带电粒子在匀强磁场中的圆周运动与动态圆模型 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_rc_capacitor_charge` | RC 电路电容器充放电图像与瞬态电流分析 | 高二 | `senior_phys_em` | 课内 |
| `phys_g11_self_induction_eddy` | 自感现象（通电/断电闪亮）、互感与涡流电磁阻尼 | 高二 | `senior_phys_em` | 课内 |
| `uni_phys_gauss_law` | 高斯定理与静电屏蔽/对称电场分布直觉 | 高二 | `senior_phys_em` | 拓展 |
| `uni_phys_thevenin_kirchhoff` | 戴维南等效电源定理与基尔霍夫定律（复杂电路降维） | 高二 | `senior_phys_em` | 拓展 |
| `phys_g11_resonance_interference` | 受迫振动共振曲线与机械波干涉/衍射（含图解） | 高二 | `senior_phys_energy_mom` | 课内 |
| `phys_g11_shm_wave` | 简谐运动、单摆周期与机械波传播 | 高二 | `senior_phys_energy_mom` | 课内 |
| `uni_phys_com_frame` | 质心参考系与约化质量（秒杀弹性碰撞与双星/弹簧模型） | 高二 | `senior_phys_energy_mom` | 拓展 |
| `p6_core_phys_doppler` | 多普勒效应与频率变化定性判断 | 高二 | `senior_phys_mechanics` | 课内 |
| `p6_core_phys_gas_laws` | 理想气体状态方程与三大实验定律图像 | 高二 | `senior_phys_mechanics` | 课内 |
| `p6_core_phys_mech_waves` | 机械波传播：波长、波速、频率及波的干涉衍射 | 高二 | `senior_phys_mechanics` | 课内 |
| `p6_core_phys_oil_film` | 分子动理论与油膜法估测分子直径 | 高二 | `senior_phys_mechanics` | 课内 |
| `p6_ext_phys_carnot_entropy` | 热力学第二定律、熵增与卡诺热机最高效率极限 | 高二 | `senior_phys_mechanics` | 拓展 |
| `p6_ext_phys_resonance_damping` | 阻尼振动、受迫振动与共振的工程利弊 | 高二 | `senior_phys_mechanics` | 拓展 |
| `p7_sp_12` | 机械波：波的传播方向与质点振动“同侧法” | 高二 | `senior_phys_modern` | 课内 |
| `phys_g11_optics_wave_refraction` | 光的折射全反射、双缝干涉与理想气体方程 | 高二 | `senior_phys_modern` | 课内 |
| `p6_core_phys_ac_transformer` | 交变电流“四值”与理想变压器动态分析 | 高三 | `senior_phys_em` | 课内 |
| `p6_core_phys_power_transmission` | 远距离高压输电与线损功率计算 | 高三 | `senior_phys_em` | 课内 |
| `p8_sp_21` | 电磁学实验：半偏法测表头内阻 & 多用电表欧姆档 | 高三 | `senior_phys_em` | 课内 |
| `phys_g12_instruments_reading` | 高中物理实验精密仪器读数（游标卡尺·螺旋测微器·多用电表） | 高三 | `senior_phys_em` | 课内 |
| `uni_phys_micro_element_ode` | 微元法与一阶微分方程建模（电磁感应单棒与空气阻力） | 高三 | `senior_phys_em` | 拓展 |
| `p7_sp_19` | 动量守恒：人船模型与反冲位移比 | 高三 | `senior_phys_energy_mom` | 课内 |
| `p7_sp_20` | 碰撞分类与“弹性正碰”秒杀公式 | 高三 | `senior_phys_energy_mom` | 课内 |
| `p8_sp_20` | 动量定理求解流体冲击力（水柱/风力/弹幕） | 高三 | `senior_phys_energy_mom` | 课内 |
| `phys_g12_rocket_fluid_momentum_ext` | 微元法动量定理：流体冲击力与火箭反冲方程（竞赛拓展） | 高三 | `senior_phys_energy_mom` | 竞赛 |
| `p8_sp_22` | 弹簧模型与“瞬间加速度突变”规律 | 高三 | `senior_phys_mechanics` | 课内 |
| `p6_core_phys_bohr_nuclear` | 氢原子能级跃迁与四大核反应方程 | 高三 | `senior_phys_modern` | 课内 |
| `p6_core_phys_photoelectric` | 光电效应方程、遏止电压与波粒二象性 | 高三 | `senior_phys_modern` | 课内 |
| `p6_ext_phys_relativity_gps` | 狭义相对论时间膨胀、质能关系与北斗/GPS 校时 | 高三 | `senior_phys_modern` | 拓展 |
| `p6_ext_phys_wien_blackbody` | 黑体辐射、维恩位移定律与红外热成像 | 高三 | `senior_phys_modern` | 拓展 |
| `p7_sp_13` | 气体实验定律：变质量问题与液柱平衡 | 高三 | `senior_phys_modern` | 课内 |
| `p7_sp_14` | 热力学第一定律与 p-V 图像面积做功 | 高三 | `senior_phys_modern` | 课内 |
| `p7_sp_15` | 光电效应图像与截止频率、遏止电压关系 | 高三 | `senior_phys_modern` | 课内 |
| `p7_sp_16` | 玻尔原子能级跃迁与电离条件 | 高三 | `senior_phys_modern` | 课内 |
| `p7_sp_17` | 核反应方程、质量亏损与比结合能 | 高三 | `senior_phys_modern` | 课内 |
| `p7_sp_18` | 光学：全反射临界角与平行玻璃砖侧移 | 高三 | `senior_phys_modern` | 课内 |
| `p8_sp_16` | 简谐运动：单摆周期公式与秒摆/失重等效 g | 高三 | `senior_phys_modern` | 课内 |
| `p8_sp_17` | 双缝干涉测波长实验与薄膜干涉（肥皂膜/牛顿环） | 高三 | `senior_phys_modern` | 课内 |
| `p8_sp_18` | 分子动理论：油膜法测分子直径与分子力/势能曲线 | 高三 | `senior_phys_modern` | 课内 |
| `p8_sp_19` | 黑体辐射、德布罗意波与动量守恒反冲火箭 | 高三 | `senior_phys_modern` | 拓展 |
| `phys_g12_compton_debroglie_ext` | 康普顿散射、光电管饱和光电流与不确定性关系（拓展） | 高三 | `senior_phys_modern` | 拓展 |
| `phys_g12_kinetic_gas_thermo2` | 分子动理论、布朗运动与热力学第二定律 | 高三 | `senior_phys_modern` | 课内 |
| `phys_g12_maxwell_polarization` | 麦克斯韦电磁场理论、光的偏振与激光特性 | 高三 | `senior_phys_modern` | 课内 |
| `phys_g12_modern_relativity` | 光电效应、玻尔原子模型与质能方程（含相对论拓展） | 高三 | `senior_phys_modern` | 课内 |
| `phys_g12_nuclear_half_life` | 原子核衰变、半衰期公式与质能核反应方程 | 高三 | `senior_phys_modern` | 课内 |

</details>

<details>
<summary><strong>化学（<code>chemistry</code>）— 113 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `chem_g9_atom_structure` | 原子结构示意图、最外层电子与化合价规律（含图解） | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_combustion_carbon` | 燃烧三条件、灭火原理与碳及其氧化物（含图解） | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_fertilizers_nutrients` | 常见化肥（氮磷钾复合肥）鉴别与六大营养素 | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_gases_solubility` | 初中三大气体制取装置与酸碱盐溶解性口诀 | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_matter_classification` | 纯净物/混合物、单质/化合物与氧化物严格判别 | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_metals_smelting` | 金属冶炼（CO 还原氧化铁）与铁生锈条件防护 | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_ph_indicators` | 酸碱指示剂变色规律、pH 试纸规范与中和反应 | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_solution_concentration` | 质量守恒定律、金属活动性与酸碱盐复分解 | 九年级 | `junior_chem_core` | 课内 |
| `chem_g9_water_electrolysis` | 水的电解实验、硬水软化与净水流程（含图解） | 九年级 | `junior_chem_core` | 课内 |
| `p6_core_chem_lab_separation` | 化学实验：分离提纯（过滤/蒸馏/萃取/结晶）与气密性检验 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_01` | 物理变化 vs 化学变化本质判据 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_02` | 空气中氧气含量测定（红磷实验）误差分析 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_03` | 氧气制取装置、收集与验满方法 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_04` | 水净化四步骤与软硬水鉴别方法 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_05` | 质量守恒定律“六不变、两必变、两可能变” | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_06` | 化学方程式书写五要素与配平技巧 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_07` | 溶解度曲线判读：交点、饱和转化与结晶选择 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_08` | 溶液配制操作步骤与量筒仰视俯视误差 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_09` | 金属与酸反应图像（等酸足金 vs 等金足酸） | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_10` | 常见酸碱物理特性：浓盐酸、浓硫酸与 NaOH | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_11` | 复分解反应三大条件与酸碱盐互查 | 九年级 | `junior_chem_core` | 课内 |
| `p7_jc_12` | 常见气体干燥与除杂先后顺序 | 九年级 | `junior_chem_core` | 课内 |
| `p8_j9c_01` | 空气中氧气含量测定（红磷）误差分析 | 九年级 | `junior_chem_core` | 课内 |
| `p8_j9c_02` | 化学式与化合价计算及微观粒子符号规范 | 九年级 | `junior_chem_core` | 课内 |
| `p8_j9c_03` | 质量守恒定律验证与密闭容器表格题 | 九年级 | `junior_chem_core` | 课内 |
| `p8_j9c_04` | 溶液配制（NaCl）误差分析与溶解度曲线 | 九年级 | `junior_chem_core` | 课内 |
| `p8_j9c_05` | 金属活动性顺序应用：滤渣与滤液成分分析 | 九年级 | `junior_chem_core` | 课内 |
| `p8_j9c_06` | 酸碱盐五大复分解反应条件与除杂原则 | 九年级 | `junior_chem_core` | 课内 |
| `chem_g10_chemical_bonds` | 离子键、共价键（极性/非极性）与配位键判别 | 高一 | `senior_chem_organic` | 课内 |
| `chem_g10_periodic_bonds` | 元素周期律、化学键与 VSEPR/晶胞计算（含拓展） | 高一 | `senior_chem_organic` | 课内 |
| `p8_sc_06` | 石油分馏/裂化/裂解与煤干馏/液化/气化对比 | 高一 | `senior_chem_organic` | 课内 |
| `p6_ext_chem_green_atom_economy` | 绿色化学“原子经济性”与零废料合成 | 高一 | `senior_chem_reaction` | 拓展 |
| `p8_sc_05` | 化学反应速率与“等效平衡”判断基础 | 高一 | `senior_chem_reaction` | 课内 |
| `chem_g10_colloids_tyndall` | 分散系分类与胶体丁达尔效应、渗析电泳 | 高一 | `senior_chem_stoich` | 课内 |
| `chem_g10_ionic_coexistence` | 高中溶液离子大量共存五大禁区 | 高一 | `senior_chem_stoich` | 课内 |
| `chem_g10_metals_nonmetals_web` | 高中核心元素化合物转化网（Na·Al·Fe·Cu 与 Cl·S·N） | 高一 | `senior_chem_stoich` | 课内 |
| `chem_g10_mole_stoichiometry` | 物质的量、阿伏伽德罗常数与浓度换算 | 高一 | `senior_chem_stoich` | 课内 |
| `chem_g10_redox_ionic` | 氧化还原配平与离子方程式书写规律 | 高一 | `senior_chem_stoich` | 课内 |
| `p6_core_chem_ionic_eq` | 离子方程式书写正误判别“六看”原则 | 高一 | `senior_chem_stoich` | 课内 |
| `p6_core_chem_metals_network` | 金属元素核心转化网：Na、Al、Fe、Cu | 高一 | `senior_chem_stoich` | 课内 |
| `p6_core_chem_mole_na` | 物质的量与阿伏加德罗常数（N_A）十大高频陷阱 | 高一 | `senior_chem_stoich` | 课内 |
| `p6_core_chem_nonmetals` | 非金属元素核心转化：Cl、S、N、Si | 高一 | `senior_chem_stoich` | 课内 |
| `p6_core_chem_periodic_law` | 元素周期律：半径、金属性/非金属性、电负性与电离能 | 高一 | `senior_chem_stoich` | 课内 |
| `p7_sc_01` | 离子共存四大排除法（色/酸碱/反应/隐含） | 高一 | `senior_chem_stoich` | 课内 |
| `p7_sc_02` | 阿伏加德罗常数 N_A 七大经典陷阱 | 高一 | `senior_chem_stoich` | 课内 |
| `p7_sc_03` | 氧化还原反应“双线桥”与电子守恒配平 | 高一 | `senior_chem_stoich` | 课内 |
| `p7_sc_04` | Fe²⁺/Fe³⁺ 转化、检验与防氧化细节 | 高一 | `senior_chem_stoich` | 课内 |
| `p7_sc_05` | 元素周期律“位-构-性”反常特例盘点 | 高一 | `senior_chem_stoich` | 课内 |
| `p7_sc_06` | Cl₂、SO₂、NH₃ 实验室制备与干燥除杂 | 高一 | `senior_chem_stoich` | 课内 |
| `p8_sc_01` | 胶体性质：丁达尔效应、聚沉与电泳陷阱 | 高一 | `senior_chem_stoich` | 课内 |
| `p8_sc_02` | 氯气漂白机制与次氯酸光照分解 | 高一 | `senior_chem_stoich` | 课内 |
| `p8_sc_03` | 钠及其氧化物（Na₂O vs Na₂O₂）关键区别 | 高一 | `senior_chem_stoich` | 课内 |
| `p8_sc_04` | 浓硫酸四大特性与 Cu/C 加热反应细节 | 高一 | `senior_chem_stoich` | 课内 |
| `chem_g11_crystal_melting_points` | 四大晶体类型（共价·离子·金属·分子）与熔沸点规律 | 高二 | `senior_chem_organic` | 课内 |
| `chem_g11_hydroxyl_acidity` | 有机化学羟基氢活泼性对比（羧酸 > 碳酸 > 苯酚 > 水 > 乙醇） | 高二 | `senior_chem_organic` | 课内 |
| `chem_g11_organic_network` | 有机化学官能团转化网与不饱和度计算 | 高二 | `senior_chem_organic` | 课内 |
| `chem_g11_polymers_chiral` | 加聚反应 vs 缩聚反应与手性碳/顺反异构 | 高二 | `senior_chem_organic` | 课内 |
| `p6_core_chem_biomolecules` | 生命基础有机物：糖类、油脂、蛋白质与合成高分子 | 高二 | `senior_chem_organic` | 课内 |
| `p6_core_chem_hydrocarbons` | 烷烃、烯烃、炔烃与芳香烃（苯及同系物） | 高二 | `senior_chem_organic` | 课内 |
| `p6_core_chem_isomers` | 同分异构体系统书写与不饱和度计算 | 高二 | `senior_chem_organic` | 课内 |
| `p6_core_chem_organic_groups` | 有机官能团特征反应与鉴别速查 | 高二 | `senior_chem_organic` | 课内 |
| `p7_sc_11` | 有机官能团检验与反应条件全清单 | 高二 | `senior_chem_organic` | 课内 |
| `p8_sc_11` | 手性碳原子判定与烯烃顺反异构条件 | 高二 | `senior_chem_organic` | 课内 |
| `chem_g11_activation_energy` | 反应热效应、活化能曲线与催化剂本质（含图解） | 高二 | `senior_chem_reaction` | 课内 |
| `chem_g11_electrochemistry` | 原电池与电解池工作原理（含盐桥图解） | 高二 | `senior_chem_reaction` | 课内 |
| `chem_g11_equilibrium_graphs` | 化学平衡图像“先拐先平、定一议二”秒判法（含图解） | 高二 | `senior_chem_reaction` | 课内 |
| `chem_g11_equilibrium_ph` | 化学平衡、盖斯定律与水溶液离子平衡 (pH/Ksp) | 高二 | `senior_chem_reaction` | 课内 |
| `chem_g11_metal_corrosion` | 金属电化学腐蚀（析氢 vs 吸氧）与防腐保护（含图解） | 高二 | `senior_chem_reaction` | 课内 |
| `chem_g11_secondary_batteries` | 高频二次电池（铅蓄 · 锂离子 · 燃料电池）电极反应书写 | 高二 | `senior_chem_reaction` | 课内 |
| `chem_g11_three_conservations` | 水溶液三大守恒（电荷 · 物料 · 质子守恒）书写通法 | 高二 | `senior_chem_reaction` | 课内 |
| `chem_g11_titration_curve` | 酸碱中和滴定曲线、指示剂选择与误差分析 | 高二 | `senior_chem_reaction` | 课内 |
| `p6_core_chem_electrochem_discharge` | 原电池与电解池全攻略：电极判断与离子放电顺序 | 高二 | `senior_chem_reaction` | 课内 |
| `p6_core_chem_equilibrium_k` | 化学平衡常数 K 与勒夏特列原理 | 高二 | `senior_chem_reaction` | 课内 |
| `p6_core_chem_ksp_precipitate` | 难溶电解质溶解平衡与溶度积 K_sp | 高二 | `senior_chem_reaction` | 课内 |
| `p6_core_chem_rate_activation` | 化学反应速率、有效碰撞与活化能 | 高二 | `senior_chem_reaction` | 课内 |
| `p6_core_chem_three_conservations` | 电解质溶液三大守恒：电荷、物料与质子守恒 | 高二 | `senior_chem_reaction` | 课内 |
| `p6_core_chem_weak_electrolyte` | 弱电解质电离平衡与稀释 pH 变化 | 高二 | `senior_chem_reaction` | 课内 |
| `p6_ext_chem_buffer_blood` | 缓冲溶液原理与人体血液 pH 稳定（7.35–7.45） | 高二 | `senior_chem_reaction` | 拓展 |
| `p6_ext_chem_titration_double` | 酸碱滴定曲线突跃点与双指示剂法测 NaOH/Na₂CO₃ | 高二 | `senior_chem_reaction` | 拓展 |
| `p7_sc_07` | 化学平衡常数 K 与转化率“三段式”套路 | 高二 | `senior_chem_reaction` | 课内 |
| `p7_sc_08` | 三大守恒（电荷/物料/质子守恒）速写规范 | 高二 | `senior_chem_reaction` | 课内 |
| `p7_sc_09` | 滴定曲线分析与指示剂选择、误差分析 | 高二 | `senior_chem_reaction` | 课内 |
| `p7_sc_10` | 电化学：隔膜池（阳/阴/质子膜）与电极书写 | 高二 | `senior_chem_reaction` | 课内 |
| `p8_sc_07` | 水解双水解常见组合与盐溶液 pH 排序口诀 | 高二 | `senior_chem_reaction` | 课内 |
| `p8_sc_08` | 水的离子积 K_w 与溶液稀释/混合 pH 计算 | 高二 | `senior_chem_reaction` | 课内 |
| `p8_sc_09` | 金属电化学腐蚀：析氢腐蚀 vs 吸氧腐蚀与防护 | 高二 | `senior_chem_reaction` | 课内 |
| `uni_chem_gibbs_free_energy` | 吉布斯自由能 ΔG = ΔH - TΔS（化学反应自发方向判据） | 高二 | `senior_chem_reaction` | 拓展 |
| `uni_chem_nernst_equation` | 能斯特方程与浓差电池（电极电势的浓度效应） | 高二 | `senior_chem_reaction` | 拓展 |
| `p6_core_chem_crystal_types` | 四大晶体类型熔沸点比较与晶胞均摊计算 | 高二 | `senior_chem_stoich` | 课内 |
| `p6_core_chem_vsepr_hybrid` | 杂化轨道理论与 VSEPR 分子空间构型 | 高二 | `senior_chem_stoich` | 课内 |
| `p6_ext_chem_coordination` | 配位键与配合物（银氨、血红素、叶绿素、EDTA） | 高二 | `senior_chem_stoich` | 拓展 |
| `p8_sc_10` | 核外电子排布规律：能级交错、泡利原理与洪特规则 | 高二 | `senior_chem_stoich` | 课内 |
| `uni_chem_delocalized_pi` | 离域大 π 键（Π_m^n）与共振结构（选必二结构压轴） | 高二 | `senior_chem_stoich` | 拓展 |
| `chem_g12_organic_synthesis_strategy` | 高考有机合成路线设计逆推法与官能团保护 | 高三 | `senior_chem_organic` | 课内 |
| `p6_ext_chem_chirality` | 手性分子、对映异构体与药物左/右旋活性差异 | 高三 | `senior_chem_organic` | 拓展 |
| `p7_sc_16` | 同分异构体书写：等效氢、酯类与芳香族计数 | 高三 | `senior_chem_organic` | 课内 |
| `p7_sc_18` | 有机合成路线：保护氨基/酚羟基与增长碳链 | 高三 | `senior_chem_organic` | 拓展 |
| `p8_sc_17` | 有机反应类型全面归纳与缩聚/加聚单体反推 | 高三 | `senior_chem_organic` | 课内 |
| `p8_sc_18` | 有机实验：乙酸乙酯制备与饱和 Na₂CO₃ 作用 | 高三 | `senior_chem_organic` | 课内 |
| `chem_g12_process_flow_strategy` | 高考化学工艺流程与有机同分异构体解题模型 | 高三 | `senior_chem_reaction` | 课内 |
| `p7_sc_15` | 难溶电解质 K_sp 溶度积与沉淀转化 | 高三 | `senior_chem_reaction` | 课内 |
| `p7_sc_19` | 盖斯定律反应热计算与速率平衡图像“先拐先平” | 高三 | `senior_chem_reaction` | 课内 |
| `p8_sc_12` | 电极反应式书写三步模板（酸性/碱性/熔融碳酸盐） | 高三 | `senior_chem_reaction` | 课内 |
| `p8_sc_13` | 化学平衡“转化率与百分含量”多重平衡图像进阶 | 高三 | `senior_chem_reaction` | 课内 |
| `p8_sc_14` | 滴定实验进阶：氧化还原滴定（KMnO₄）与返滴定计算 | 高三 | `senior_chem_reaction` | 课内 |
| `p6_ext_chem_crystal_color` | 过渡金属离子显色原因（d-d 跃迁与晶体场分裂） | 高三 | `senior_chem_stoich` | 拓展 |
| `p7_sc_12` | 价层电子对互斥（VSEPR）与杂化轨道速算 | 高三 | `senior_chem_stoich` | 课内 |
| `p7_sc_13` | 晶体类型判断与晶胞均摊法（密度公式） | 高三 | `senior_chem_stoich` | 课内 |
| `p7_sc_14` | 配合物结构：配体、配位数与 σ/π 键数统计 | 高三 | `senior_chem_stoich` | 课内 |
| `p7_sc_17` | 工业流程题：浸出、调 pH 除杂与焙烧套路 | 高三 | `senior_chem_stoich` | 课内 |
| `p7_sc_20` | 化学实验综合：防倒吸、冷凝回流与减压抽滤 | 高三 | `senior_chem_stoich` | 课内 |
| `p8_sc_15` | 物质结构综合：键能/键长/键角与沸点/溶解度解释模板 | 高三 | `senior_chem_stoich` | 课内 |
| `p8_sc_16` | 化学实验：定量测定（热重分析 TG / 气量法）规范 | 高三 | `senior_chem_stoich` | 课内 |

</details>

<details>
<summary><strong>生物（<code>biology</code>）— 118 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `bio_g7_cell_photosynthesis` | 动植物细胞结构与光合/呼吸作用 | 七年级 | `junior_bio_core` | 课内 |
| `bio_g7_flower_seed` | 花的结构、双受精与果实/种子发育对应关系（含图解） | 七年级 | `junior_bio_core` | 课内 |
| `bio_g7_human_circulation` | 人体血液循环（体循环与肺循环）及反射弧结构 | 七年级 | `junior_bio_core` | 课内 |
| `bio_g7_microscope_imaging` | 光学显微镜构造、成像倒像规律与放大倍数计算 | 七年级 | `junior_bio_core` | 课内 |
| `bio_g7_urine_formation` | 泌尿系统与尿液形成两步过程（含图解） | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_01` | 动植物细胞结构区别与临时装片防气泡 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_02` | 生物体结构层次与细胞分化组织 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_03` | 被子植物花的结构、传粉受精与果实形成 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_04` | 蒸腾作用、气孔开闭与导管筛管分工 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_05` | 人体六大营养素与三大消化液/酶对应表 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_06` | 呼吸运动：吸气与呼气时膈肌、胸廓与气压变化 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_07` | 心脏四腔瓣膜与动静脉血判别陷阱 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_08` | 反射弧五结构判定与条件/非条件反射 | 七年级 | `junior_bio_core` | 课内 |
| `p7_jb_09` | 眼球耳结构与视觉/听觉形成部位 | 七年级 | `junior_bio_core` | 课内 |
| `p8_j7b_01` | 显微镜使用：放大倍数、物像移动与明暗调节 | 七年级 | `junior_bio_core` | 课内 |
| `p8_j7b_02` | 动植物细胞结构对比与临时装片滴液差异 | 七年级 | `junior_bio_core` | 课内 |
| `p8_j7b_03` | 生物体结构层次：植物缺“系统” | 七年级 | `junior_bio_core` | 课内 |
| `p8_j7b_04` | 种子萌发条件与幼根/叶芽发育对应 | 七年级 | `junior_bio_core` | 课内 |
| `p8_j7b_05` | 消化系统：三大营养物消化起点与终点产物 | 七年级 | `junior_bio_core` | 课内 |
| `p8_j7b_06` | 尿液形成：肾小球过滤 vs 肾小管重吸收 | 七年级 | `junior_bio_core` | 课内 |
| `bio_g8_heredity_evolution` | 基因显隐性、伴性性别决定与达尔文自然选择学说 | 八年级 | `junior_bio_core` | 课内 |
| `bio_g8_infectious_immunity` | 传染病流行三环节、预防三措施与特异性免疫 | 八年级 | `junior_bio_core` | 课内 |
| `bio_g8_microbes_symmetry` | 细菌、真菌与病毒结构本质区别 | 八年级 | `junior_bio_core` | 课内 |
| `p7_jb_10` | 细菌、真菌与病毒结构及生殖对比 | 八年级 | `junior_bio_core` | 课内 |
| `p7_jb_11` | 动物类群进化特征：鱼、两栖、爬行、鸟、哺乳 | 八年级 | `junior_bio_core` | 课内 |
| `p7_jb_12` | 传染病三环节与人体三道免疫防线 | 八年级 | `junior_bio_core` | 课内 |
| `p7_jb_13` | 染色体、DNA、基因关系与生男生女概率 | 八年级 | `junior_bio_core` | 课内 |
| `p7_jb_14` | 植物无性生殖：嫁接、扦插与组织培养 | 八年级 | `junior_bio_core` | 课内 |
| `p7_jb_15` | 生物多样性保护与急救常识（CPR/出血类型） | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_01` | 鱼/两栖/爬行/鸟/哺乳五大脊椎动物特征对比 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_02` | 节肢动物与线虫/环节/软体无脊椎动物辨析 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_03` | 运动系统：骨、关节与骨骼肌协作关系 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_04` | 细菌 vs 真菌 vs 病毒结构与生殖对比 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_05` | 发酵生活应用：酵母菌/乳酸菌/醋酸菌/霉菌 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_06` | 植物无性生殖：嫁接、扦插、组织培养细节 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_07` | 昆虫完全变态 vs 不完全变态及鸟卵结构 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_08` | 基因控制性状与显隐性判断、生男生女概率 | 八年级 | `junior_bio_core` | 课内 |
| `p8_j8b_09` | 传染病预防三措施与特异性/非特异性免疫 | 八年级 | `junior_bio_core` | 课内 |
| `bio_g10_cell_division` | 有丝分裂与减数分裂染色体/DNA变化规律 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_dna_replication_struct` | DNA 双螺旋结构、碱基计算与半保留复制（含图解） | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_enzyme_atp` | 酶的本质特性、影响因素曲线与 ATP-ADP 循环（含图解） | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_mendel_genetics` | 孟德尔遗传定律、9:3:3:1 变式与中心法则 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_mutations_variations` | 基因突变、基因重组与染色体变异三大可遗传变异对比 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_organelles_transport` | 细胞器分工合作与物质跨膜运输方式全解 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_photosynthesis_respiration` | 光合作用与细胞呼吸定量计算（总/净光合） | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_protein_calc` | 蛋白质氨基酸脱水缩合与肽键/分子量定量计算 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `bio_g10_transcription_translation` | 基因表达（转录与翻译）、密码子简并性与表观遗传 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_atp_energy` | ATP 分子结构与 ATP-ADP 相互转化 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_membrane_transport` | 细胞膜流动镶嵌模型与物质跨膜运输方式 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_mitosis_meiosis` | 有丝分裂 vs 减数分裂图像判别与曲线变化 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_organelles_secretion` | 细胞器分工与分泌蛋白合成运输路径 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_01` | 细胞膜结构与物质跨膜运输方式辨析 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_02` | 酶的特性与“探究温度/pH 对酶活性”选材陷阱 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_03` | 细胞呼吸各阶段场所、耗能与无氧呼吸产热 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_04` | 光合作用突变条件（断光/断 CO₂）物质变化 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_05` | 有丝分裂 vs 减数分裂图像辨析三步口诀 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_06` | DNA 复制与转录翻译碱基计算比例 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_01` | 细胞器“双层/单层/无膜”与结构功能分类 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_02` | 质壁分离与复原实验选材及自动复原条件 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_03` | 光合色素提取与层析结果四条带顺序 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_04` | 细胞衰老、凋亡与坏死及细胞全能性对比 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_05` | 孟德尔“假说—演绎法”每一步精确对应 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_06` | 基因突变/基因重组/染色体变异三大可遗传变异区分 | 高一 | `senior_bio_cell_genetics` | 课内 |
| `uni_bio_michaelis_menten` | 酶促反应米氏方程与竞争/非竞争抑制剂图像辨析 | 高一 | `senior_bio_cell_genetics` | 拓展 |
| `p6_core_bio_dna_replication` | DNA 双螺旋结构、碱基互补配对与半保留复制计算 | 高二 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_evolution_hw` | 现代生物进化理论与哈迪-温伯格遗传平衡定律 | 高二 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_transcription_translation` | 转录、翻译与中心法则碱基-氨基酸数量比 | 高二 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_variations` | 三大可遗传变异对比：基因突变、基因重组、染色体变异 | 高二 | `senior_bio_cell_genetics` | 课内 |
| `p6_ext_bio_abo_blood` | ABO 血型复等位基因遗传与交叉配血原理 | 高二 | `senior_bio_cell_genetics` | 拓展 |
| `p7_sb_07` | 遗传系谱图判定与伴 X 隐/显口诀 | 高二 | `senior_bio_cell_genetics` | 课内 |
| `uni_bio_epigenetics` | 表观遗传机制进阶：DNA 甲基化、组蛋白乙酰化与非编码 RNA | 高二 | `senior_bio_cell_genetics` | 拓展 |
| `bio_g11_community_succession` | 群落种间关系、演替类型（初生 vs 次生）与碳循环 | 高二 | `senior_bio_homeostasis` | 课内 |
| `bio_g11_ecosystem_stability` | 生态系统抵抗力稳定性 vs 恢复力稳定性与负反馈调节 | 高二 | `senior_bio_homeostasis` | 课内 |
| `bio_g11_homeostasis_ecology` | 神经-体液-免疫稳态与种群/生态能量流动 | 高二 | `senior_bio_homeostasis` | 课内 |
| `bio_g11_hormones_immunity` | 激素分级反馈调节、免疫三道防线与植物五大激素 | 高二 | `senior_bio_homeostasis` | 课内 |
| `bio_g11_plant_hormones` | 五大植物激素生理作用协同/拮抗与生长素两重性 | 高二 | `senior_bio_homeostasis` | 课内 |
| `bio_g11_synapse_nerve` | 神经冲动传导、突触结构与兴奋单向传递（含图解） | 高二 | `senior_bio_homeostasis` | 课内 |
| `p6_core_bio_ecosystem_energy` | 生态系统能量流动与物质循环（10%~20% 效率） | 高二 | `senior_bio_homeostasis` | 课内 |
| `p6_core_bio_hormone_balance` | 激素分级调节、血糖/体温/水盐平衡 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p6_core_bio_immunity` | 免疫调节：体液免疫 vs 细胞免疫协同机制 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p6_core_bio_nerve_synapse` | 神经调节：静息/动作电位、兴奋传导与突触传递 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p6_core_bio_plant_hormones` | 植物生长素两重性与五大植物激素协同/拮抗 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p6_core_bio_population_curves` | 种群数量增长 J 型/S 型曲线与估算方法 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p6_ext_bio_predator_prey` | 捕食者与被捕食者周期震荡（Lotka-Volterra 模型直觉） | 高二 | `senior_bio_homeostasis` | 拓展 |
| `p7_sb_08` | 神经调节：静息/动作电位与兴奋双向/单向传递 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p7_sb_09` | 体液调节：血糖、体温与水盐三大平衡通路 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p7_sb_10` | 免疫调节：特异性免疫细胞识别能力大盘点 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p7_sb_11` | 生态能量流动：输入总能量与粪便归属 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p8_sb_07` | 反射弧损伤定位与兴奋传导速度差异 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p8_sb_08` | 过敏反应、自身免疫病与免疫缺陷病三病区分 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p8_sb_09` | 其他植物激素协同与拮抗作用速查 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p8_sb_10` | 群落演替：初生演替 vs 次生演替与标志阶段 | 高二 | `senior_bio_homeostasis` | 课内 |
| `p8_sb_11` | 生态工程四大基本原理（自生/循环/协调/整体） | 高二 | `senior_bio_homeostasis` | 课内 |
| `bio_g12_cell_engineering` | 植物组织培养（脱分化/再分化）与动物细胞核移植/胚胎工程 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `bio_g12_gene_engineering_pcr` | 基因工程工具、PCR 扩增定量与单克隆抗体（选必三） | 高三 | `senior_bio_cell_genetics` | 课内 |
| `bio_g12_microbiology_fermentation` | 传统发酵技术、微生物纯培养与稀释涂布平板计数 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_cell_fermentation` | 细胞工程与发酵工程核心技术对比 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p6_core_bio_genetic_engineering` | 基因工程三大工具与四步核心操作流程 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p6_ext_bio_gel_electrophoresis` | 琼脂糖凝胶电泳与 DNA 条带迁移速度判读 | 高三 | `senior_bio_cell_genetics` | 拓展 |
| `p6_ext_bio_pcr_math` | PCR 扩增原理、循环计算与引物设计规则 | 高三 | `senior_bio_cell_genetics` | 拓展 |
| `p6_ext_bio_phylogenetic_tree` | 分子进化与系统发育树（进化树）判读 | 高三 | `senior_bio_cell_genetics` | 拓展 |
| `p7_sb_14` | 遗传学：表观遗传（DNA 甲基化）与基因印记 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_15` | PCR 扩增原理、引物设计及电泳方向 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_16` | 基因工程：质粒双酶切与筛选重组质粒 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_17` | 发酵工程与微生物选择/鉴别培养基 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_18` | 动物细胞工程：单克隆抗体两次筛选 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_19` | 自由组合定律 9:3:3:1 变式与致死计算 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p7_sb_20` | 生物实验设计：自变量、因变量与对照原则 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_12` | 现代生物进化理论：基因频率计算与物种形成 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_13` | 细胞呼吸与光合作用“综合坐标曲线”拐点读图 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_14` | 植物细胞工程：植物组织培养 vs 植物体细胞杂交 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_15` | 胚胎工程：体外受精、卵裂与胚胎移植细节 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_16` | DNA 粗提取与鉴定及琼脂糖凝胶电泳 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p8_sb_18` | 基因定位：判断基因在常/X 染色体或同源区段 | 高三 | `senior_bio_cell_genetics` | 课内 |
| `p6_ext_bio_nernst_membrane` | 膜电位形成机理：钾钠泵与静息电位定量直觉 | 高三 | `senior_bio_homeostasis` | 拓展 |
| `p7_sb_12` | 植物激素调节：生长素极性运输与双重性 | 高三 | `senior_bio_homeostasis` | 课内 |
| `p7_sb_13` | 种群数量增长：J 形 vs S 形曲线及 K/2 应用 | 高三 | `senior_bio_homeostasis` | 课内 |
| `p8_sb_17` | 生态足迹、生物多样性三层次与三大价值区分 | 高三 | `senior_bio_homeostasis` | 课内 |

</details>

<details>
<summary><strong>历史（<code>history</code>）— 110 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `his_p5_ancient_science_medicine` | 中国古代四大发明与农学、医学、数学巅峰成就 | 七年级 | `junior_history_core` | 课内 |
| `his_p5_han_wudi_consolidation` | 汉武帝大一统措施：推恩令·尊崇儒术·盐铁官营 | 七年级 | `junior_history_core` | 课内 |
| `his_p5_qin_centralization` | 秦朝专制主义中央集权制度的建立 | 七年级 | `junior_history_core` | 课内 |
| `his_p5_tang_prosperity_anlushan` | 贞观之治、开元盛世与安史之乱转折 | 七年级 | `junior_history_core` | 课内 |
| `his_p5_warring_states_shangyang` | 商鞅变法与秦国崛起的历史逻辑 | 七年级 | `junior_history_core` | 课内 |
| `history_g7_dynasties_timeline` | 中国古代朝代更替主线与制度演变 | 七年级 | `junior_history_core` | 课内 |
| `history_g7_hundred_schools` | 春秋战国“百家争鸣”四大学派核心主张 | 七年级 | `junior_history_core` | 课内 |
| `history_g7_silk_road` | 丝绸之路开辟、西域都护与郑和下西洋（含图解） | 七年级 | `junior_history_core` | 课内 |
| `p7_jh_01` | 夏商周青铜器、甲骨文与春秋五霸/战国七雄 | 七年级 | `junior_history_core` | 课内 |
| `p7_jh_02` | 隋唐大运河、贞观开元与中外交流人物 | 七年级 | `junior_history_core` | 课内 |
| `p7_jh_03` | 宋元科技、市舶司与《清明上河图》市民文化 | 七年级 | `junior_history_core` | 课内 |
| `p7_jh_04` | 明清边疆管辖体系全梳理（台·藏·疆·东北） | 七年级 | `junior_history_core` | 课内 |
| `p8_j7h_01` | 商鞅变法与秦统一六国的制度奠基 | 七年级 | `junior_history_core` | 课内 |
| `p8_j7h_02` | 丝绸之路开辟路线与西域都护设置意义 | 七年级 | `junior_history_core` | 课内 |
| `p8_j7h_03` | 隋唐盛世：“大运河”三点四段与“贞观/开元” | 七年级 | `junior_history_core` | 课内 |
| `p8_j7h_04` | 明清君主专制强化与“闭关锁国”政策影响 | 七年级 | `junior_history_core` | 课内 |
| `his_p5_liberation_war_campaigns` | 解放战争进程：战略防御 → 战略反攻 → 三大战役 → 渡江战役 | 八年级 | `junior_history_core` | 课内 |
| `his_p5_long_march_zunyi` | 工农武装割据、红军长征与遵义会议 | 八年级 | `junior_history_core` | 课内 |
| `his_p5_may_fourth_cpc` | 五四运动与中国共产党诞生及国民革命 | 八年级 | `junior_history_core` | 课内 |
| `his_p5_modern_social_life` | 中国近代社会生活、交通通讯与大众传媒变迁 | 八年级 | `junior_history_core` | 课内 |
| `his_p5_opium_wars_treaties` | 两次鸦片战争与近代不平等条约体系 | 八年级 | `junior_history_core` | 课内 |
| `history_g8_anti_japanese_liberation` | 抗日战争全民族抗战与解放战争三大战役 | 八年级 | `junior_history_core` | 课内 |
| `history_g8_modern_china_timeline` | 中国近代史屈辱与探索双主线（1840–1949） | 八年级 | `junior_history_core` | 课内 |
| `p7_jh_05` | 中国近代史上关键节点时间轴（1840–1949） | 八年级 | `junior_history_core` | 课内 |
| `p7_jh_08` | 新中国初期巩固政权与社会主义三大改造 | 八年级 | `junior_history_core` | 课内 |
| `p8_j8h_01` | 洋务运动、戊戌变法与辛亥革命探索阶梯 | 八年级 | `junior_history_core` | 课内 |
| `p8_j8h_02` | 五四运动与中国共产党诞生的历史转折 | 八年级 | `junior_history_core` | 课内 |
| `p8_j8h_03` | 井冈山道路与红军长征、遵义会议 | 八年级 | `junior_history_core` | 课内 |
| `p8_j8h_04` | 解放战争三大战役与渡江战役时间线 | 八年级 | `junior_history_core` | 课内 |
| `p8_j8h_05` | 抗美援朝、土地改革与“一五”计划成就 | 八年级 | `junior_history_core` | 课内 |
| `p8_j8h_06` | “一国两制”实践与港澳回归、海峡两岸交流 | 八年级 | `junior_history_core` | 课内 |
| `p8_j8h_07` | 新中国科技国防“两弹一星”与航天/农业成就 | 八年级 | `junior_history_core` | 课内 |
| `history_g9_bourgeois_revolutions` | 英美法早期资产阶级革命与三大纲领文献 | 九年级 | `junior_history_core` | 课内 |
| `history_g9_industrial_revolutions` | 世界近现代史：两次工业革命与二战后国际格局 | 九年级 | `junior_history_core` | 课内 |
| `p7_jh_06` | 九年级世界古代史：亚历山大·罗马·拜占庭·日本大化改新 | 九年级 | `junior_history_core` | 课内 |
| `p7_jh_07` | 九年级二战四大国际会议（开罗·德黑兰·雅尔塔·波茨坦） | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_01` | 四大文明古国成就与古希腊雅典民主实质 | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_02` | 西欧中世纪庄园、大学兴起与《罗马民法大全》 | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_03` | 新航路开辟（迪亚士/达伽马/哥伦布/麦哲伦） | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_04` | 英法美三国资产阶级革命文献与政体对比 | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_05` | 马克思主义诞生（1848《共产党宣言》）与巴黎公社 | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_06` | 俄国 1861 改革、日本明治维新与美国内战 | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_07` | 一战、凡尔赛—华盛顿体系与二战转折点 | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_08` | 俄国十月革命与苏联社会主义建设（两个五年计划） | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_09` | 欧洲联合、日本崛起、万隆会议与非洲独立年 | 九年级 | `junior_history_core` | 课内 |
| `p8_j9h_10` | 经济全球化（WTO）与世界多极化趋势 | 九年级 | `junior_history_core` | 课内 |
| `his_p5_age_of_discovery` | 新航路开辟与早期殖民扩张（全球联系的建立） | 高一 | `senior_history_core` | 课内 |
| `his_p5_cold_war_crises` | 冷战格局的形成、演进与典型危机事件 | 高一 | `senior_history_core` | 课内 |
| `his_p5_ext_ancient_civilizations` | 世界古代四大河谷文明与大帝国交流 | 高一 | `senior_history_core` | 课内 |
| `his_p5_ext_medieval_europe` | 中世纪西欧：封君封臣制、庄园经济与城市自治 | 高一 | `senior_history_core` | 课内 |
| `his_p5_greece_rome` | 古希腊民主政治与古罗马法律体系 | 高一 | `senior_history_core` | 课内 |
| `his_p5_latin_america_asia_awakening` | 亚非拉民族独立运动与“亚洲觉醒” | 高一 | `senior_history_core` | 课内 |
| `his_p5_meiji_restoration` | 日本明治维新与俄国1861年农奴制改革对比 | 高一 | `senior_history_core` | 课内 |
| `his_p5_ming_qing_economy_thought` | 明清农耕经济新现象与明末清初进步思潮 | 高一 | `senior_history_core` | 课内 |
| `his_p5_modernization_explorations` | 近代中国救亡图存四层探索：器物→制度→思想 | 高一 | `senior_history_core` | 课内 |
| `his_p5_prc_diplomacy_reform` | 新中国外交成就与改革开放历史进程 | 高一 | `senior_history_core` | 课内 |
| `his_p5_renaissance_enlightenment` | 西方人文主义三大浪潮：文艺复兴·宗教改革·启蒙运动 | 高一 | `senior_history_core` | 课内 |
| `his_p5_shang_zhou_systems` | 商周政治制度：分封制、宗法制与礼乐制 | 高一 | `senior_history_core` | 课内 |
| `his_p5_song_centralization_economy` | 两宋重文轻武、二府三司与商业革命 | 高一 | `senior_history_core` | 课内 |
| `his_p5_taiping_movement` | 太平天国运动：《天朝田亩制度》与《资政新篇》对比 | 高一 | `senior_history_core` | 课内 |
| `his_p5_tang_institutions` | 隋唐制度创新：三省六部制、科举制与两税法 | 高一 | `senior_history_core` | 课内 |
| `his_p5_two_industrial_revolutions` | 两次工业革命深度对比与世界市场最终形成 | 高一 | `senior_history_core` | 课内 |
| `his_p5_wang_anshi_reform` | 北宋王安石变法：青苗法·募役法·保甲法与历史争议 | 高一 | `senior_history_core` | 课内 |
| `his_p5_war_resistance_victory` | 全民族抗战：正面战场与敌后战场的战略配合 | 高一 | `senior_history_core` | 课内 |
| `his_p5_wei_jin_ethnicity` | 魏晋南北朝政权更迭、民族交融与北魏孝文帝改革 | 高一 | `senior_history_core` | 课内 |
| `his_p5_ww1_ww2_systems` | 两次世界大战与国际秩序演变：凡尔赛-华盛顿 → 雅尔塔体系 | 高一 | `senior_history_core` | 课内 |
| `his_p5_yuan_ming_qing_autocracy` | 元明清中央集权与君主专制的顶峰 | 高一 | `senior_history_core` | 课内 |
| `history_g10_centralization_evolution` | 中国古代中央集权、选官与赋税制度演进 | 高一 | `senior_history_core` | 课内 |
| `history_g10_prc_reform_opening` | 现代中国：新中国成立、社会主义探索与改革开放历程 | 高一 | `senior_history_core` | 课内 |
| `p7_sh_01` | 春秋战国“礼崩乐坏”与百家争鸣对应关系 | 高一 | `senior_history_core` | 课内 |
| `p7_sh_02` | 汉武帝大一统措施与唐宋中央官制演变 | 高一 | `senior_history_core` | 课内 |
| `p7_sh_03` | 宋元经济重心南移完成与市民文化兴起 | 高一 | `senior_history_core` | 课内 |
| `p8_sh_01` | 秦至清“地方行政制度”演变（郡县→道/州→行省） | 高一 | `senior_history_core` | 课内 |
| `p8_sh_02` | 儒家思想演变脉络（先秦→汉→宋明→明清之际） | 高一 | `senior_history_core` | 课内 |
| `p8_sh_03` | 中国近代民族资本主义发展“曲折五阶段” | 高一 | `senior_history_core` | 课内 |
| `his_p5_decolonization_multipolar` | 二战后世界殖民体系瓦解、冷战终结与全球化挑战 | 高二 | `senior_history_core` | 课内 |
| `his_p5_ext_ancient_civil_service` | 中国古代选官制度演变：世官→察举→九品中正→科举 | 高二 | `senior_history_core` | 课内 |
| `his_p5_ext_ancient_tax_evolution` | 中国古代赋税与户籍制度演变总规律 | 高二 | `senior_history_core` | 课内 |
| `his_p5_ext_silk_road_maritime` | 陆上与海上丝绸之路演变及中外文明互鉴 | 高二 | `senior_history_core` | 课内 |
| `his_p5_ext_western_civil_service` | 近代西方文官制度建立与现代国家治理 | 高二 | `senior_history_core` | 课内 |
| `his_p5_ext_world_currency_system` | 世界货币体系演变：金本位 → 布雷顿森林体系 → 牙买加体系 | 高二 | `senior_history_core` | 课内 |
| `his_p5_soviet_us_economic_models` | 20世纪两大经济模式调整：新经济政策·苏联模式·罗斯福新政 | 高二 | `senior_history_core` | 课内 |
| `his_p5_uk_us_fr_constitutions` | 近代西方资产阶级代议制确立：英·美·法·德对比 | 高二 | `senior_history_core` | 课内 |
| `history_g11_cold_war_globalization` | 二战后两极冷战格局、布雷顿森林体系与世界多极化 | 高二 | `senior_history_core` | 课内 |
| `history_g11_world_modern_market` | 世界近代史：新航路开辟、启蒙运动与资本主义世界市场 | 高二 | `senior_history_core` | 课内 |
| `p7_sh_04` | 古代赋税制度演变：租庸调制→两税法→一条鞭法→摊丁入亩 | 高二 | `senior_history_core` | 课内 |
| `p7_sh_05` | 近代中国外交与条约体系（不平等→独立自主） | 高二 | `senior_history_core` | 课内 |
| `p7_sh_06` | 选官制度演变：世官制→察举制→九品中正→科举制 | 高二 | `senior_history_core` | 课内 |
| `p8_sh_04` | 古代中国货币与世界金融体系（金本位→布雷顿森林→牙买加） | 高二 | `senior_history_core` | 课内 |
| `p8_sh_05` | 近代西方文官制度建立（英国 1854–1870）与影响 | 高二 | `senior_history_core` | 课内 |
| `p8_sh_06` | 古代法律体系对比：《唐律疏议》 vs 《十二铜表法》 | 高二 | `senior_history_core` | 课内 |
| `p8_sh_07` | 中华文化圈辐射与东亚/南亚/美洲文明交流 | 高二 | `senior_history_core` | 课内 |
| `p8_sh_08` | 新航路开辟后的物种交换与全球贸易网 | 高二 | `senior_history_core` | 课内 |
| `his_p5_ext_historiography_essay` | 高考历史开放性小论文（观点论证题）满分四步法 | 高三 | `senior_history_core` | 课内 |
| `history_g12_historiography_methods` | 历史史料实证原则（一手/二手史料 · 孤证不立 · 二重证据法） | 高三 | `senior_history_core` | 拓展 |
| `p7_sh_07` | 抗日战争：两条战线配合与伟大历史意义 | 高三 | `senior_history_core` | 课内 |
| `p7_sh_08` | 新中国改革开放历程与经济体制转型节点 | 高三 | `senior_history_core` | 课内 |
| `p7_sh_09` | 史料实证与史学研究核心原则 | 高三 | `senior_history_core` | 课内 |
| `p7_sh_10` | 西方人文精神三大浪潮与科学革命联动 | 高三 | `senior_history_core` | 课内 |
| `p7_sh_11` | 两次工业革命对比与资本主义世界市场形成 | 高三 | `senior_history_core` | 课内 |
| `p7_sh_12` | 罗斯福新政 vs 苏联新经济政策 vs 战时共产主义 | 高三 | `senior_history_core` | 课内 |
| `p7_sh_13` | 二战后冷战格局、美苏两极与多极化趋势 | 高三 | `senior_history_core` | 课内 |
| `p8_sh_09` | 近代中国思想解放：师夷长技→维新→三民主义→马克思主义 | 高三 | `senior_history_core` | 课内 |
| `p8_sh_10` | 中国古代科技四大特点与明清落后西方的原因 | 高三 | `senior_history_core` | 课内 |
| `p8_sh_11` | 古代农业/手工业经营形态：小农经济与官私手工业 | 高三 | `senior_history_core` | 课内 |
| `p8_sh_12` | 20 世纪国际关系演进：凡尔赛—华盛顿→雅尔塔→多极化 | 高三 | `senior_history_core` | 课内 |
| `p8_sh_13` | 二战后西方“福利国家”与凯恩斯主义/新自由主义 | 高三 | `senior_history_core` | 课内 |
| `p8_sh_14` | 高考历史“小论文（观点论证）”12 分满分框架 | 高三 | `senior_history_core` | 课内 |
| `uni_his_annales_longue_duree` | 年鉴学派“长时段”史学理论（高考历史大论文降维框架） | 高三 | `senior_history_core` | 拓展 |
| `uni_his_global_history` | 全球史观与“大分流”理论（中外历史关联题核心视角） | 高三 | `senior_history_core` | 拓展 |

</details>

<details>
<summary><strong>道法 / 政治（<code>politics</code>）— 92 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `pol_p5_primary_rules_teamwork` | 小学道德与法治：规则意识、诚实守信与绿色生活 | 五年级 | `primary_politics_core` | 课内 |
| `politics_g6_constitution_basics` | 宪法是国家根本法与未成年人保护 | 六年级 | `primary_politics_core` | 课内 |
| `p8_j7po_01` | 认识自己与做更好的自己（接纳/欣赏/扬长避短） | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_02` | 友谊的特质、澄清与呵护友谊原则 | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_03` | 师生交往：教学相长与亦师亦友 | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_04` | 敬畏生命、珍视生命与增强生命韧性 | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_05` | 青春期情绪与情感：管理情绪与传递正能量 | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_06` | 青春有格：“行己有耻”与“止于至善” | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_07` | 个人与集体：集体力量、规则冲突与小团体主义 | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_08` | 法律的特征、作用与道德的联系区别 | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_09` | 未成年人“六大保护”精准辨析 | 七年级 | `junior_politics_core` | 课内 |
| `p8_j7po_10` | 依法办事与树立法治意识 | 七年级 | `junior_politics_core` | 课内 |
| `p7_jpol_01` | 八上道德与法治：亲社会行为、诚信与关爱他人 | 八年级 | `junior_politics_core` | 课内 |
| `p7_jpol_02` | 八下道法：我国基本经济与政治制度细化 | 八年级 | `junior_politics_core` | 课内 |
| `p7_jpol_03` | 八下国家机构职权细辨：监察委·法院·检察院·政府 | 八年级 | `junior_politics_core` | 课内 |
| `p8_j8po_01` | 合理利用网络：双刃剑与媒介素养 | 八年级 | `junior_politics_core` | 课内 |
| `p8_j8po_02` | 社会规则：自由与规则关系、改进规则 | 八年级 | `junior_politics_core` | 课内 |
| `p8_j8po_03` | 违法分类：民事/行政/刑事及犯罪三大特征 | 八年级 | `junior_politics_core` | 课内 |
| `p8_j8po_04` | 坚持中国共产党领导与国家一切权力属于人民 | 八年级 | `junior_politics_core` | 课内 |
| `p8_j8po_05` | 公民基本权利与基本义务精准分类 | 八年级 | `junior_politics_core` | 课内 |
| `p8_j8po_06` | 我国国家机构：权力/行政/监察/审判/检察 | 八年级 | `junior_politics_core` | 课内 |
| `p8_j8po_07` | 自由、平等、公平与正义的价值与守护 | 八年级 | `junior_politics_core` | 课内 |
| `pol_p5_jr_constitution_rights` | 初中道法：宪法核心价值、国家机构体系与依宪治国 | 八年级 | `junior_politics_core` | 课内 |
| `pol_p5_jr_morality_law_core` | 初中道法核心专题：情绪调控·网络素养·国家安全·民族团结 | 八年级 | `junior_politics_core` | 课内 |
| `politics_g8_crime_vs_illegal` | 一般违法行为与犯罪（刑事违法）的本质区别 | 八年级 | `junior_politics_core` | 课内 |
| `politics_g8_rights_duties` | 公民基本权利与义务及我国基本制度 | 八年级 | `junior_politics_core` | 课内 |
| `politics_g8_state_organs` | 我国五大国家机构职权体系辨析 | 八年级 | `junior_politics_core` | 课内 |
| `p7_jpol_04` | 九上道法：民主形式、法治政府与文化自信 | 九年级 | `junior_politics_core` | 课内 |
| `p7_jpol_05` | 九下道法：和平与发展时代主题与人类命运共同体 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_01` | 我国现阶段主要矛盾与改革开放地位 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_02` | 建设创新型国家：科技第一生产力与人才/教育地位 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_03` | 全过程人民民主：两大形式与五种民主实践 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_04` | 厉行法治与依法治国“十六字方针” | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_05` | 中华文化、民族精神与社会主义核心价值观 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_06` | 美丽中国：人与自然和谐共生与两山理论 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_07` | 民族团结与“一个中国原则”是两岸关系政治基础 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_08` | 中国梦“两个一百年”与“四个自信” | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_09` | 世界舞台上的中国：负责任大国与共商共建共享 | 九年级 | `junior_politics_core` | 课内 |
| `p8_j9po_10` | 青少年职业规划与终生学习、敬业精神 | 九年级 | `junior_politics_core` | 课内 |
| `pol_p5_jr_reform_opening_dream` | 初中九年级道法：改革开放、民主法治、文明家园与民族复兴 | 九年级 | `junior_politics_core` | 课内 |
| `politics_g9_innovation_green` | 九年级道法核心国策：创新驱动、科教兴国与绿色发展 | 九年级 | `junior_politics_core` | 课内 |
| `p7_spo_01` | 两个“毫不动摇”：公有制主体与非公经济地位 | 高一 | `senior_politics_core` | 课内 |
| `p7_spo_02` | 市场调节“三大弊端”与宏观调控“财政 vs 货币” | 高一 | `senior_politics_core` | 课内 |
| `p7_spo_03` | 收入分配三层次：初次/再分配/第三次分配 | 高一 | `senior_politics_core` | 课内 |
| `p7_spo_04` | 我国根本政治制度与基本政治制度精确区分 | 高一 | `senior_politics_core` | 课内 |
| `p8_spo_01` | 新时代“高质量发展”与新发展理念（五理念精准配对） | 高一 | `senior_politics_core` | 课内 |
| `p8_spo_02` | 社会保障体系“四支柱”区分（保险/救助/福利/优抚） | 高一 | `senior_politics_core` | 课内 |
| `p8_spo_03` | 中国共产党执政方式：科学/民主/依法执政 | 高一 | `senior_politics_core` | 课内 |
| `p8_spo_04` | 全面依法治国“总目标”与四大主体联动（法治国家/政府/社会） | 高一 | `senior_politics_core` | 课内 |
| `pol_p5_cpc_leadership_nature` | 中国共产党的性质、宗旨、执政理念与执政方式 | 高一 | `senior_politics_core` | 课内 |
| `pol_p5_ext_income_distribution` | 我国个人收入分配与社会保障体系（三次分配） | 高一 | `senior_politics_core` | 课内 |
| `pol_p5_new_development_concepts` | 新发展理念与高质量发展体系 | 高一 | `senior_politics_core` | 课内 |
| `pol_p5_peoples_congress_system` | 人民代表大会制度与协商民主体系 | 高一 | `senior_politics_core` | 课内 |
| `pol_p5_rule_of_law` | 全面依法治国：科学立法·严格执法·公正司法·全民守法 | 高一 | `senior_politics_core` | 课内 |
| `pol_p5_socialist_market_economy` | 我国基本经济制度：所有制、分配制度与社会主义市场经济 | 高一 | `senior_politics_core` | 课内 |
| `politics_g10_democracy_rule_of_law` | 社会主义市场经济、全过程人民民主与依法治国 | 高一 | `senior_politics_core` | 课内 |
| `politics_g10_economic_curves` | 高中经济均衡价格、需求弹性与供给曲线移动判别 | 高一 | `senior_politics_core` | 课内 |
| `uni_pol_game_theory_externality` | 博弈论（囚徒困境）与外部性/公共物品（市场失灵的深层根源） | 高一 | `senior_politics_core` | 拓展 |
| `uni_pol_opportunity_cost_margin` | 微观经济学核心：机会成本、边际效用递减与沉没成本 | 高一 | `senior_politics_core` | 拓展 |
| `p7_spo_05` | 唯物辩证法：主要矛盾 vs 矛盾的主要方面 | 高二 | `senior_politics_core` | 课内 |
| `p7_spo_06` | 认识论：真理三大特性与实践是检验唯一标准 | 高二 | `senior_politics_core` | 课内 |
| `p7_spo_07` | 文化传承与创新：民族文化/外来文化/革命文化 | 高二 | `senior_politics_core` | 课内 |
| `p7_spo_08` | 当代国际政治：国家利益、联合国与多边主义 | 高二 | `senior_politics_core` | 课内 |
| `p8_spo_05` | 哲学两大基本派别（唯物 vs 唯心）与四大具体形态 | 高二 | `senior_politics_core` | 课内 |
| `p8_spo_06` | 唯物辩证法：联系观与整体/部分系统优化 | 高二 | `senior_politics_core` | 课内 |
| `p8_spo_07` | 唯物辩证法：发展观（量变质变、前进性与曲折性） | 高二 | `senior_politics_core` | 课内 |
| `p8_spo_08` | 历史唯物主义：社会存在与社会意识、人民群众地位 | 高二 | `senior_politics_core` | 课内 |
| `p8_spo_09` | 国际政治：国家政体与政党/利益集团类型 | 高二 | `senior_politics_core` | 课内 |
| `p8_spo_10` | 经济全球化：跨国公司、贸易顺差与“引进来/走出去” | 高二 | `senior_politics_core` | 课内 |
| `pol_p5_ext_culture_innovation` | 必修四文化板块：文化功能、民族精神与文化强国建设 | 高二 | `senior_politics_core` | 课内 |
| `pol_p5_historical_materialism_values` | 唯物史观与人生价值：社会基本矛盾、群众史观与价值观导向 | 高二 | `senior_politics_core` | 课内 |
| `pol_p5_materialism_dialectics` | 马克思主义哲学：唯物论与唯物辩证法核心原理 | 高二 | `senior_politics_core` | 课内 |
| `pol_p5_practice_truth_cognition` | 马克思主义认识论：实践决定认识与真理的客观性、具体性、条件性 | 高二 | `senior_politics_core` | 课内 |
| `politics_g11_culture_inheritance` | 中华优秀传统文化创造性转化与文化自信 | 高二 | `senior_politics_core` | 课内 |
| `politics_g11_epistemology_history` | 马克思主义认识论与唯物史观核心原理（必修四） | 高二 | `senior_politics_core` | 课内 |
| `p7_spo_09` | 法律与生活：民事侵权归责原则与劳动维权 | 高三 | `senior_politics_core` | 课内 |
| `p7_spo_10` | 法律与生活：合同效力、违约金与定金罚则 | 高三 | `senior_politics_core` | 课内 |
| `p7_spo_11` | 逻辑与思维：三段论四条规则与换位推理 | 高三 | `senior_politics_core` | 课内 |
| `p7_spo_12` | 逻辑与思维：归纳推理（求同/求异/共变法）与辩证思维 | 高三 | `senior_politics_core` | 课内 |
| `p8_spo_11` | 法律与生活：民事财产权（用益物权 vs 担保物权） | 高三 | `senior_politics_core` | 课内 |
| `p8_spo_12` | 法律与生活：夫妻财产（共同 vs 个人）与法定继承顺序 | 高三 | `senior_politics_core` | 课内 |
| `p8_spo_13` | 法律与生活：诉讼举证责任倒置与管辖法院原则 | 高三 | `senior_politics_core` | 课内 |
| `p8_spo_14` | 逻辑与思维：必要/充分假言推理与联言/选言规则 | 高三 | `senior_politics_core` | 课内 |
| `pol_p5_civil_law_contracts` | 选必二《法律与生活》：民事权利、合同、婚姻继承与劳动维权 | 高三 | `senior_politics_core` | 课内 |
| `pol_p5_ext_dialectical_thinking` | 选必三：辩证思维与创新思维（发散·聚合·逆向·超前） | 高三 | `senior_politics_core` | 课内 |
| `pol_p5_family_labor_law` | 《法律与生活》高频专题：婚姻家庭、劳动合同与消费者维权 | 高三 | `senior_politics_core` | 课内 |
| `pol_p5_intl_organizations` | 当代国际政治与经济：多极化、主权国家与国际组织 | 高三 | `senior_politics_core` | 课内 |
| `pol_p5_logic_thinking` | 选必三《逻辑与思维》：三大思维规律与演绎/归纳推理 | 高三 | `senior_politics_core` | 课内 |
| `politics_g12_civil_law_rights` | 民法典核心原则、人格权/物权/合同与侵权责任（选必二） | 高三 | `senior_politics_core` | 课内 |
| `politics_g12_dialectics` | 唯物辩证法四大规律与形式逻辑三段论（含拓展） | 高三 | `senior_politics_core` | 课内 |
| `politics_g12_global_politics` | 当代国际政治与经济（多极化 · 国际组织 · 经济全球化） | 高三 | `senior_politics_core` | 课内 |
| `politics_g12_logic_syllogism` | 形式逻辑三大基本规律与三段论推理规则（课外深化） | 高三 | `senior_politics_core` | 拓展 |

</details>

<details>
<summary><strong>地理（<code>geography</code>）— 89 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `geo_g7_contours_climate` | 等高线地形判读与秦岭—淮河地理分界线 | 七年级 | `junior_geo_core` | 课内 |
| `geo_g7_lat_lon_climates` | 经纬网定位、东西半球划分与世界主要气候类型 | 七年级 | `junior_geo_core` | 课内 |
| `geo_g7_plate_tectonics` | 板块构造学说、六大板块与火山地震带（含图解） | 七年级 | `junior_geo_core` | 课内 |
| `geo_p5_ext_map_scale_direction` | 初中地图三要素：比例尺、方向判读与图例 | 七年级 | `junior_geo_core` | 课内 |
| `geo_p5_jr_polar_regions` | 两极地区地理对比：北极（海洋）vs 南极（冰雪高原） | 七年级 | `junior_geo_core` | 课内 |
| `geo_p5_world_key_regions` | 世界重点地理区域：东南亚·中东·欧洲西部·撒哈拉以南非洲 | 七年级 | `junior_geo_core` | 课内 |
| `p7_jg_01` | 经纬线长度方向特征与五带划分 | 七年级 | `junior_geo_core` | 课内 |
| `p7_jg_02` | 等高线五大地形部位与坡度陡缓判读 | 七年级 | `junior_geo_core` | 课内 |
| `p7_jg_03` | 气温时空变化规律与影响气候三大主因 | 七年级 | `junior_geo_core` | 课内 |
| `p7_jg_04` | 世界人口、三大人种、六大语言与三大宗教 | 七年级 | `junior_geo_core` | 课内 |
| `p7_jg_05` | 世界主要大国地理特征速览（日·俄·印·澳·美·巴） | 七年级 | `junior_geo_core` | 课内 |
| `p8_j7g_01` | 地球自转与公转产生的地理现象对比 | 七年级 | `junior_geo_core` | 课内 |
| `p8_j7g_02` | 经纬网定位与东西半球/南北半球划分 | 七年级 | `junior_geo_core` | 课内 |
| `p8_j7g_03` | 板块构造学说：六大板块与红海/地中海/喜马拉雅 | 七年级 | `junior_geo_core` | 课内 |
| `p8_j7g_04` | 亚洲自然环境：“中间高四周低”与放射状河流 | 七年级 | `junior_geo_core` | 课内 |
| `p8_j7g_05` | 世界典型区域定位：东南亚/中东/欧洲西部/撒哈拉以南非洲 | 七年级 | `junior_geo_core` | 课内 |
| `geo_g8_china_four_regions` | 中国四大地理区域划分与主导界线（含图解） | 八年级 | `junior_geo_core` | 课内 |
| `geo_g8_yangtze_yellow_river` | 长江与黄河水文特征、水能开发与生态治理对比 | 八年级 | `junior_geo_core` | 课内 |
| `geo_p5_china_terrain_monsoon` | 中国三级阶梯地形、季风气候与自然灾害分布 | 八年级 | `junior_geo_core` | 课内 |
| `geo_p5_jr_china_agriculture_industry` | 初中中国经济地理：南稻北麦、四大工业基地与铁路五纵三横 | 八年级 | `junior_geo_core` | 课内 |
| `p7_jg_06` | 中国人口黑河—腾冲线与民族“大杂居、小聚居” | 八年级 | `junior_geo_core` | 课内 |
| `p7_jg_07` | 中国水资源时空分布不均与土地利用类型 | 八年级 | `junior_geo_core` | 课内 |
| `p7_jg_08` | 长江与黄河各河段特征、病害与治理细分 | 八年级 | `junior_geo_core` | 课内 |
| `p7_jg_09` | 中国四大地理区域特征与主导分界线细化 | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_01` | 我国三级阶梯分界线与地形区归属速查 | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_02` | 我国季风区与非季风区分界线及雨带推移 | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_03` | 长江“水能宝库/黄金水道”与黄河“地上河”治理 | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_04` | 我国主要铁路干线“五纵三横”与交通枢纽 | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_05` | 北方地区：东北三省“白山黑水”与黄土高原 | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_06` | 南方地区：长三角/珠三角与港澳“前店后厂” | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_07` | 西北地区：干旱气候成因、塔里木盆地与西气东输 | 八年级 | `junior_geo_core` | 课内 |
| `p8_j8g_08` | 青藏地区：高寒农牧业、三江源“中华水塔” | 八年级 | `junior_geo_core` | 课内 |
| `geo_g10_atmosphere_currents` | 三圈环流、洋流分布与工农业区位分析模型 | 高一 | `senior_geo_core` | 课内 |
| `geo_g10_greenhouse_radiation` | 大气受热过程、温室效应与热力环流（含图解） | 高一 | `senior_geo_core` | 课内 |
| `geo_g10_ocean_currents` | 全球大洋表层洋流分布规律（北顺南逆）及地理影响 | 高一 | `senior_geo_core` | 课内 |
| `geo_g10_solar_altitude_time` | 地球公转、正午太阳高度角与地方时计算 | 高一 | `senior_geo_core` | 课内 |
| `geo_g10_three_cell_circulation` | 全球三圈环流、七大气压带与六大风带（含图解） | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_agriculture_location` | 农业区位因素分析与世界主要农业地域类型 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_atmospheric_thermal_circ` | 热力环流典型应用：海陆风·山谷风·城市热岛环流 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_climate_types_judgment` | 世界气候类型“以温定带、以水定型”判读全法 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_earth_rotation_time` | 地球自转与地方时、区时、国际日期变更线计算 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_ext_soil_formation` | 土壤剖面结构与五大成土因素（气候·生物·母质·地形·时间） | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_gis_rs_gnss` | 地理信息技术“3S”精准辨析：RS · GNSS(北斗) · GIS | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_industry_location_transfer` | 工业区位导向类型、工业集聚与产业转移规律 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_population_urbanization` | 人口增长模式、人口迁移推拉理论与城市功能分区 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_rock_cycle_structure` | 岩石圈三大类岩石转化与地质构造（背斜·向斜·断层） | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_service_industry_location` | 服务业区位因素与数字经济/现代物流空间格局 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_solar_altitude_daylength` | 正午太阳高度角计算与昼夜长短变化规律 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_transport_location_impact` | 交通运输线/点区位选择与对区域发展的影响 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_water_cycle_river_supply` | 水循环环节、人类干预与河流五大补给类型 | 高一 | `senior_geo_core` | 课内 |
| `geo_p5_weather_systems` | 常见天气系统：冷锋、暖锋、准静止锋与气旋/反气旋 | 高一 | `senior_geo_core` | 课内 |
| `p7_sg_01` | 热力环流、海陆风/山谷风与热岛效应细节 | 高一 | `senior_geo_core` | 课内 |
| `p7_sg_02` | 海水性质（温度/盐度/密度）与表层洋流影响 | 高一 | `senior_geo_core` | 课内 |
| `p8_sg_01` | 世界主要气候类型成因、特征与非地带性分布 | 高一 | `senior_geo_core` | 课内 |
| `p8_sg_02` | 地质作用：内力（褶皱/断层）与外力（流水/风力/冰川） | 高一 | `senior_geo_core` | 课内 |
| `p8_sg_03` | 水循环环节、人类干预影响与水量平衡分析 | 高一 | `senior_geo_core` | 课内 |
| `p8_sg_04` | 大气受热过程：“太阳暖大地→大地暖大气→大气还大地” | 高一 | `senior_geo_core` | 课内 |
| `uni_geo_geostrophic_wind` | 大气动力学基础：水平气压梯度力、地转风与高空急流 | 高一 | `senior_geo_core` | 拓展 |
| `geo_g11_landforms_urbanization` | 内外力地貌演化、岩石圈物质循环与城市化/产业转移 | 高二 | `senior_geo_core` | 课内 |
| `geo_p5_desertification_loess` | 中国两大生态治理专题：西北荒漠化与黄土高原水土流失 | 高二 | `senior_geo_core` | 课内 |
| `geo_p5_ext_enso_monsoon` | 海-气相互作用：沃克环流、厄尔尼诺与拉尼娜现象 | 高二 | `senior_geo_core` | 拓展 |
| `geo_p5_ext_karst_danxia_fluvial` | 典型地貌演化专题：喀斯特·丹霞·雅丹·河流阶地·三角洲 | 高二 | `senior_geo_core` | 课内 |
| `geo_p5_natural_zones_differentiation` | 地理环境整体性与三大地域分异规律 | 高二 | `senior_geo_core` | 课内 |
| `geo_p5_river_basin_development` | 流域综合开发与跨流域调水（田纳西河·长江·南水北调） | 高二 | `senior_geo_core` | 课内 |
| `p7_sg_03` | 太阳视运动、正午太阳高度与日出日落方位 | 高二 | `senior_geo_core` | 课内 |
| `p7_sg_04` | 锋面气旋判读与冷暖锋雨区位置 | 高二 | `senior_geo_core` | 课内 |
| `p7_sg_05` | 自然带地域分异规律与雪线/林线高度判定 | 高二 | `senior_geo_core` | 课内 |
| `p7_sg_06` | 河流水文特征 vs 水系特征答题模板 | 高二 | `senior_geo_core` | 课内 |
| `p8_sg_05` | 人口迁移推拉理论、人口老龄化与资源环境承载力 | 高二 | `senior_geo_core` | 课内 |
| `p8_sg_06` | 时区换算与国际日期变更线（东加西减） | 高二 | `senior_geo_core` | 课内 |
| `p8_sg_07` | 气压带风带季节移动与“三圈环流”气候对应 | 高二 | `senior_geo_core` | 课内 |
| `p8_sg_08` | 土壤形成五大因素与植被/动物对环境适应 | 高二 | `senior_geo_core` | 课内 |
| `uni_geo_central_place_weber` | 人文地理三大经典区位论：杜能农业圈 · 韦伯工业论 · 克里斯泰勒中心地理论 | 高二 | `senior_geo_core` | 拓展 |
| `geo_g12_regional_ecology` | 荒漠化、水土流失成因与流域综合开发治理（人文区域） | 高三 | `senior_geo_core` | 课内 |
| `geo_p5_ext_carbon_neutrality_resources` | 国家资源安全、能源转型与“双碳”目标地理分析 | 高三 | `senior_geo_core` | 课内 |
| `geo_p5_ocean_resources_rights` | 海洋空间资源开发、海洋权益与海冰/海雾/风暴潮 | 高三 | `senior_geo_core` | 课内 |
| `p7_sg_07` | 农业区位因素与“光照 vs 热量”“昼夜温差”辨析 | 高三 | `senior_geo_core` | 课内 |
| `p7_sg_08` | 工业区位导向型、产业集聚与产业转移影响 | 高三 | `senior_geo_core` | 课内 |
| `p7_sg_09` | 城市功能区布局与风向/河流污染防控 | 高三 | `senior_geo_core` | 课内 |
| `p7_sg_10` | 交通运输线区位（高铁/桥梁/隧道）与“以桥代路” | 高三 | `senior_geo_core` | 课内 |
| `p7_sg_11` | 等值线图“大于大、小于小”与弯曲判读通法 | 高三 | `senior_geo_core` | 课内 |
| `p7_sg_12` | 生态脆弱区治理：荒漠化、水土流失与湿地保护 | 高三 | `senior_geo_core` | 课内 |
| `p7_sg_13` | “3S”地理信息技术精准辨析（RS/GIS/GNSS） | 高三 | `senior_geo_core` | 课内 |
| `p8_sg_09` | 资源枯竭型城市转型与区域产业结构升级 | 高三 | `senior_geo_core` | 课内 |
| `p8_sg_10` | 资源跨区域调配（南水北调/西电东送/西气东输）评价 | 高三 | `senior_geo_core` | 课内 |
| `p8_sg_11` | 海洋空间资源与国家海洋权益（领海/专属经济区） | 高三 | `senior_geo_core` | 课内 |
| `p8_sg_12` | 国家粮食安全：“藏粮于地、藏粮于技”与耕地红线 | 高三 | `senior_geo_core` | 课内 |
| `p8_sg_13` | “碳达峰、碳中和”与新能源布局区位因素 | 高三 | `senior_geo_core` | 课内 |
| `p8_sg_14` | 高考地理综合大题“要素拆分+因果链条”答题法 | 高三 | `senior_geo_core` | 课内 |

</details>

<details>
<summary><strong>小学科学（<code>science</code>）— 14 张卡片</strong></summary>

| 卡片 ID | 标题 | 年级 | 大类 ID | 属性 |
| --- | --- | --- | --- | --- |
| `science_g2_magnets_circuits` | 磁铁磁极相互作用与简单闭合电路 | 二年级 | `primary_science_core` | 课内 |
| `p6_core_sci_weather_instruments` | 天气观测要素：气温、降水量、风向与风级 | 三年级 | `primary_science_core` | 课内 |
| `science_g3_food_chain_plants` | 绿色植物器官功能、食物链与生态平衡 | 三年级 | `primary_science_core` | 课内 |
| `science_g3_rocks_soil` | 岩石三大成因分类与土壤成分 | 三年级 | `primary_science_core` | 课内 |
| `p6_core_sci_control_variable` | 小学科学探究方法：对比实验与单一变量控制 | 四年级 | `primary_science_core` | 课内 |
| `science_g4_human_digestion` | 人体消化系统与呼吸系统核心器官分工 | 四年级 | `primary_science_core` | 课内 |
| `science_g4_sound_propagation` | 声音的产生、传播介质与响度/音调区别（含图解） | 四年级 | `primary_science_core` | 课内 |
| `p6_core_sci_seed_germination` | 植物种子萌发条件与蒸腾/光合作用基础 | 五年级 | `primary_science_core` | 课内 |
| `science_g5_light_pinhole` | 光的直线传播、小孔成像与光速（含图解） | 五年级 | `primary_science_core` | 课内 |
| `science_g5_sun_earth_moon` | 日地月三球运动、月相变化与日食月食 | 五年级 | `primary_science_core` | 课内 |
| `science_g5_water_cycle_energy` | 水的三态变化与自然界水循环 | 五年级 | `primary_science_core` | 课内 |
| `p6_core_sci_seasons_shadows` | 地球公转、四季更替与正午影子长短规律 | 六年级 | `primary_science_core` | 课内 |
| `science_g6_electromagnet` | 电磁铁磁性强弱决定因素与可再生能源 | 六年级 | `primary_science_core` | 课内 |
| `science_g6_simple_machines` | 简单机械（杠杆 · 滑轮 · 轮轴 · 斜面）与能量转化 | 六年级 | `primary_science_core` | 课内 |

</details>

<!-- BUILTIN_CARD_CATALOG_END -->
