# IB组卷 Skill

供 Codex 等支持 `SKILL.md` 的 AI 代理使用的物理组卷工作流：按教学范围选题、对照练习册去重，以原生 PDF 内容拼版，并检查封面、页眉、分值、题号、图号和页码。支持用户指定的 IB 或 A Level 真题来源。

附带可填写的 **两页 DOCX 封面模板**，包括学生信息栏、考试说明及第二页交叉框。学校名称等字段需要填写，学校标志可自行添加。

## 安装到 Codex

克隆仓库，再把整个目录复制到个人 skills 目录。若配置过 `CODEX_HOME`，请使用该目录下的 `skills`；否则使用以下默认位置。

Windows PowerShell：

```powershell
git clone https://github.com/fffuuufffuuu/ib-paper-assembly.git
$skillRoot = Join-Path $env:USERPROFILE '.codex\skills'
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
Copy-Item -LiteralPath '.\ib-paper-assembly' -Destination $skillRoot -Recurse
```

macOS / Linux：

```bash
git clone https://github.com/fffuuufffuuu/ib-paper-assembly.git
mkdir -p ~/.codex/skills
cp -R ib-paper-assembly ~/.codex/skills/
```

安装后应能找到 `~/.codex/skills/ib-paper-assembly/SKILL.md`。若同名目录已存在，先备份已有自定义内容，再更新。重新打开 Codex 会话后可用 `$ib-paper-assembly` 调用。其他代理请按其技能加载机制使用本目录。

## 教师使用前请自行准备题库

本仓库不附带历年试卷和评分标准。[IB 版权规定](https://www.ibo.org/terms-and-conditions/intellectual-property)和 [Cambridge 转载说明](https://help.cambridgeinternational.org/hc/en-gb/articles/203544371-Can-I-reproduce-Cambridge-past-examination-papers-on-the-school-s-website-my-website)对试题的复制和公开分发有限制。请使用学校或个人获准使用的原版 PDF，仅在本地组卷。

1. 找到安装后的 `ib-paper-assembly/SKILL.md`。将解压后的 IB 物理试卷放入同级的 `assets/past-papers/IB/`。只有要混用 A Level 真题时，才需要准备 `assets/past-papers/AL/` 并在组卷要求中说明。
2. 保留考季、时区、SL/HL 和卷型信息。需要答案时，把对应评分标准也放在相应考季目录中。以下文件名仅作示例。

```text
ib-paper-assembly/
├── SKILL.md
└── assets/past-papers/
    ├── IB/2025-May/
    │   ├── Physics_paper_2_TZ1_HL.pdf
    │   └── Physics_paper_2_TZ1_HL_markscheme.pdf
    └── AL/2022/                         # 可选
        ├── 9702_s22_qp_42.pdf
        └── 9702_s22_ms_42.pdf
```

Skill 会递归查找子目录，无需创建清单。已有题库可直接告诉助手 IB 和 AL 各自的文件夹路径，不用再复制一份。Git 默认忽略放入上述目录的本地材料。

## 使用前准备

向代理提供可读取的文件或目录：

- 原版题目 PDF 和对应官方 mark scheme。
- 已学章节、年级、SL/HL、允许使用的考试来源及所需题型。
- 已有试卷、练习册和其他必须避开的材料。
- 考试名称/序号、时长、学校与课程信息；缺失的必要信息会先询问。
- 如有自定义封面，直接提供该模板；它优先于附带模板。

练习册和考纲由使用者提供。所有路径按当前项目确认，无固定盘符要求。输出默认放在当前项目 `Output/`，也可以指定其他位置。

## 使用示例

### 组卷

```text
使用 $ib-paper-assembly。
为 DP10 SL 的 Exam 2 制作考卷，考试时长 100 minutes。
范围：测量、不确定度、矢量、运动学和抛体运动。
需要 20 道英文选择题，并与附件结构题合并。
允许 IB 和 A Level 来源。真题库在……，练习册在……。
避开练习册原题和近似变式；已有结构题考过的能力尽量不要重复。
采用两页封面模板。所有答案写在单独答题纸上，结构题不加答题留白。
交付学生卷 PDF 和独立选择题答案 PDF。
```

### 修改已有试卷

```text
使用 $ib-paper-assembly 修改附件 PDF。
封面考试名称为 Exam 3，时长 90 minutes。
所有页眉统一为 EXAM3/PHYSICS/DP10/SL/ENG。
第 8 题需要换成误差计算题，先给我看候选原题，确认后再替换。
保留其他内容，替换后检查题号、分页、分值，并同步更新选择题答案。
```

### 查找结构题小问

```text
使用 $ib-paper-assembly。
找一道 A Level 结构题中的误差传递计算小问，不要选择题。
公式和数据应已给出；避开附件试卷与练习册里的原题和近似变式。
提供原题 PDF、原题号/子问号、分值和对应官方答案源文件及页码。
```

### 比较最终版本

```text
使用 $ib-paper-assembly。
比较 final.pdf 与 previous.pdf 的格式变化，单独核对封面和各页页眉。
说明比较基准，区分文字、数据、刻度变化与位置、字号、间距变化。
只报告，不修改文件。
```

## 封面字段

模板位于 `assets/Exam paper cover- DP.docx`。复制到工作目录后填写下列字段，再导出和检查分页：

| 字段 | 示例 / 含义 |
|---|---|
| `{{SCHOOL_NAME}}` | 学校名称 |
| `{{COURSE}}` | DP 10 PHYSICS STANDARD LEVEL |
| `{{EXAM_NAME}}` | Exam 2 |
| `{{DURATION}}` | 100 minutes |
| `{{HEADER}}` | EXAM2/PHYSICS/DP10/SL/ENG |
| `{{MC_MARKS}}` | 选择题总分 |
| `{{TOTAL_MARKS}}` | 全卷总分 |
| `{{PAGES}}` | 最终总页数，包含封面和装订空白页 |

考试信息以当前用户确认为准。封面、共同页眉、说明和已要求的答案文件保持一致；不能照搬示例中的考试信息。模板第二页须保留；新文字过长时要重新检查分页。修改字段时保留原来的形状、分页及锚点。

## 工具环境

AI 代理需要本地文件读写、PDF 文本提取、PDF 渲染及查看渲染结果的能力。常用 Python 库列在 `requirements.txt`，可按任务需要安装：

```bash
python -m pip install -r requirements.txt
```

DOCX 模板可用 Microsoft Word 或其他可靠 Office 转换器导出 PDF。Windows Word 自动化仅在环境支持时使用；其他平台应使用当地可用的工具并重新核对图形、公式和分页。字体随平台不同可能变化，模板不附带字体文件。

## 核心规则

- 使用原版 PDF 内容流保留文字、公式和矢量图；渲染图片用于检查。
- 去重比较题干、情境、图形及求解操作，不能仅以文字相似度判定。
- 模板只确定布局；考试名称、时长和课程信息必须先确认。
- 默认将题目册补齐为 4 的倍数页，用户可以覆盖此装订约定。
- 修改题干需有明确指示；换题或调序后同步已交付的答案。
- 渲染检查封面、每页页眉、题号、图号、刻度、页码及分值。

该 Skill 由 AI 代理结合本地工具执行。`SKILL.md` 是工作入口，`references/pdf-editing.md` 提供容易出错的 PDF 编辑细节。流程和模板适用于不同项目；示例中的考试参数不作为默认值。

## 目录

```text
ib-paper-assembly/
├── SKILL.md
├── README.md
├── LICENSE
├── requirements.txt
├── agents/openai.yaml
├── assets/past-papers/{IB,AL}/  # 本地题库空目录
├── assets/Exam paper cover- DP.docx
└── references/pdf-editing.md
```

## 许可

本仓库提供的工作流、说明和中性封面模板采用 MITNC-1.1 协议。真题、mark scheme、字体和学校标志按其各自的使用条件处理。

## 选题与质检

按范围选题时，默认比较最近五个可用年份，保留最新考季，按适用考纲和 SL/HL 复核每个小问。交付前复查排除材料，并提供独立的教师选题记录 `*_Map.html`。排版核对包括图表引用与字距、答案分页及局部修订前后的逐页比对。
