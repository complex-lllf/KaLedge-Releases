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
