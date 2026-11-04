<div align="center">

<img src="docs/assets/banner.svg" alt="Oral History Toolkit banner" width="100%">

# Oral History Toolkit

**把访谈逐字稿整理成忠实、可复核的整理稿——方法论驱动的 Pass 1「去口语化」流水线。**

Pass 1 去口语化 · 机读 `term_lock` 契约 · 长文分块整理 · 一致性与忠实度双门 · 字级审阅包

**简体中文** · [**English**](README.md)

<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="许可证：MIT"></a>
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.9+"></a>
<a href="https://github.com/LeoLin990405/oral-interview-transcription-skill/actions/workflows/test.yml"><img src="https://github.com/LeoLin990405/oral-interview-transcription-skill/actions/workflows/test.yml/badge.svg" alt="CI：tests"></a>
<a href="docs/reference.md"><img src="https://img.shields.io/badge/deps-stdlib_only-0EA5E9?style=flat-square" alt="仅标准库"></a>
<a href="oral-history-master/requirements.txt"><img src="https://img.shields.io/badge/optional-docx_%2F_xlsx-8B5CF6?style=flat-square" alt="可选 docx 与 xlsx 导入"></a>

</div>

> [!NOTE]
> **当前状态。** 仓库包含两个 Agent Skill：`oral-history-master`（Pass 1 流水线）与
> `oral-history-quality-guard`（交付前审计），另有 13 个 Python 脚本、24 个 `unittest` 用例，
> 以及一份可复核的合成 demo。Pass 2 书面化作为签字后的独立工作流单独记录。许可证为 MIT。

## ✨ 特性

- **存真优先于可读。** 操作冲突的优先级固定为 保护 > 转换 > 语境 > 清除；前后矛盾保留并标注，绝不做圆场；「大概」「记不清」这类不确定表述照录，不改成肯定。
- **两道工序分离。** Pass 1 去口语化在本仓库完成；Pass 2 发表级书面化是独立工作流，必须在受访人签署 Pass 1 整理稿后才能开始。
- **机读执行契约。** `term_lock.md` 保存术语表、受访人语气画像与整理开关；Editor 每整理一块前都重读，抵抗长文上下文漂移。
- **长文分块处理。** chunker 按边界切分并带重叠与进度锚；跨块术语一致性由脚本校验，不靠记忆。
- **双重确定性质量门。** `consistency_checker` 抓术语变体残留；`fidelity_checker` 抓字数比异常、新增数字或专名、不确定表述被删。
- **字级审阅包。** Markdown 对照稿、浏览器审阅页与 Word 修订均由同一份 diff 生成，而不是模型自报的改动数量。
- **对抗式审计。** 配套 quality-guard skill 按七个维度逐说话轮次核查，逐块给出 `PASS` 或 `NEEDS FIX`。
- **本地运行，仅用标准库。** 核心流水线要求 Python 3.9+，无需第三方包；只有导入 `.docx` / `.xlsx` 时才需要 `python-docx` 与 `openpyxl`。
- **三种文类，同一尺度。** 口述史、播客、通用访谈共用同一套红线，只在默认语气词力度与交付提醒上不同。

## 🧠 架构

```mermaid
flowchart LR
    T[逐字转写稿] --> I[transcript_ingest]
    I --> G[glossary_extractor]
    G --> S{{"Surveyor：edit_spec + term_lock"}}
    S -->|"用户确认"| C[chunker]
    C --> E{{"Editor：逐块去口语化"}}
    E --> D[consistency_checker + fidelity_checker]
    D -->|"error：返工该块"| E
    D --> R[diff_reporter + package_review]
    R --> Q{{"Quality Guard：对抗式审计"}}
    Q -->|"NEEDS FIX"| E
    Q --> O[审阅包 + 待签字整理稿]
```

流水线严格串行：每一步消费上一步的产物，只有方针师的「整理方针确认」会硬停等待用户。实现布局：
[`oral-history-master/scripts/`](oral-history-master/scripts/) 放确定性脚本，
[`references/`](oral-history-master/references/) 放角色定义与整理标准，
[`templates/`](oral-history-master/templates/) 放两份契约，
[`workflows/`](oral-history-master/workflows/) 放续跑与 Pass 2 流程。A/B/C/D 四类处理方法背后的
方法论见 [`references/methodology.md`](oral-history-master/references/methodology.md)；
改动尺度由 [`references/examples.md`](oral-history-master/references/examples.md) 的对照范例确定。

## 🚀 快速开始

**要求：** Python 3.9+（macOS、Linux 或 Windows）。核心流水线无需安装任何包。可选：
`python-docx>=1.1.0` 与 `openpyxl>=3.1.0`，仅在转写稿为 `.docx` 或 `.xlsx` 时需要。

```sh
git clone https://github.com/LeoLin990405/oral-interview-transcription-skill.git
cd oral-interview-transcription-skill
python3 --version          # 3.9 或更高
```

先跑单元测试，再对自带的合成 demo 跑流水线的确定性部分：

```sh
cd oral-history-master
python3 -m unittest discover tests -v

cd scripts
python3 run_pipeline.py check demo
cat ../projects/demo/review/质检总览.md
```

demo 内容全部虚构。它已包含归一后的源稿、三个整理块与完整审阅包，因此不接模型、不用 API key
也能直接查看产物：

| 看这里 | 内容 |
|---|---|
| [`projects/demo/sources/raw.txt`](oral-history-master/projects/demo/sources/raw.txt) | 输入：带语气词、口误、方言与前后矛盾的口语转写 |
| [`projects/demo/output/整理稿.md`](oral-history-master/projects/demo/output/整理稿.md) | 输出：Pass 1 去口语化整理稿 |
| [`projects/demo/review/对照稿.md`](oral-history-master/projects/demo/review/对照稿.md) | 逐段字级 diff，附原始与整理全文 |
| [`projects/demo/review/审阅稿.html`](oral-history-master/projects/demo/review/审阅稿.html) | 浏览器审阅页，红删绿增 |
| [`projects/demo/review/待核对清单.md`](oral-history-master/projects/demo/review/待核对清单.md) | 所有 `⚠` 待核对项（人名与专名） |

处理自己的转写稿（手动模式）：

```sh
cd oral-history-master/scripts
python3 project_manager.py init my_interview
python3 project_manager.py import my_interview ~/transcripts/interview.txt --move
python3 transcript_ingest.py my_interview
python3 glossary_extractor.py my_interview

# Surveyor：读 sources/ingested.md，填写 edit_spec.md 与 term_lock.md，然后确认方针
python3 chunker.py my_interview

# Editor：逐块整理 work/chunks/chunk_NNN.md → work/edited/chunk_NNN.edited.md
python3 consistency_checker.py my_interview
python3 fidelity_checker.py my_interview
python3 diff_reporter.py my_interview
python3 package_review.py my_interview
```

> [!TIP]
> 规则回答「为什么改」，对照范例决定「改到什么程度」。先让 Editor 对齐
> [`references/examples.md`](oral-history-master/references/examples.md)——仓库明确指出，
> 整理质量的天花板取决于范例质量，而非规则数量。

## 🧩 作为 Agent Skill 使用

两个目录都是带 `SKILL.md` frontmatter 的 Agent Skill。把它们放进兼容 Agent 的 skills 目录
（例如 `~/.claude/skills/`），由 Agent 编排整条流水线：

```text
oral-history-master/
oral-history-quality-guard/
```

然后提供转写稿并说，例如「用 oral-history-master 整理这篇转写稿」或
"use oral-history-master on this transcript"。

| 用法 | 运行内容 | 适合 |
|---|---|---|
| Agent Skill（推荐） | Agent 承担方针师与整理者判断，步骤之间调用脚本，并在 Step 7 跑 QA 门 | 完整流程，含角色纪律与审计 |
| 手动脚本 | 你自己跑确定性脚本，并亲自做每一次整理判断 | 完全掌控，或逐件检查产物 |
| 仅确定性部分 | `run_pipeline.py prep` / `check` 与 `make smoke` | 复现 demo 或排查工具问题 |

Agent 只在「整理方针确认」处停一次：文类、用途、仿真度、开关、术语表、存真红线与规模提示
打包给用户确认，之后各步自动推进。交付前必须过 quality-guard 审计——需要明确说明已逐轮次核查
捏造、伪造确定性、圆场矛盾与方言抹除。

## 🗂️ 流水线与脚本

脚本只做确定性机械活，「去口语化」判断始终由 Agent 角色完成。完整说明见
[`oral-history-master/scripts/README.md`](oral-history-master/scripts/README.md) 与
[`docs/reference.md`](docs/reference.md)。

| 脚本 | 作用 |
|---|---|
| `project_manager.py` | 访谈项目的 `init` / `import` / `validate` / `status` |
| `transcript_ingest.py` | 清洗、说话人分离、时间戳归一，不改字 |
| `glossary_extractor.py` | 预扫专名，并聚类转写稿中已存在的变体写法 |
| `chunker.py` | 按边界分块，带重叠与进度锚 |
| `consistency_checker.py` | 跨块术语、标签、标记一致性 |
| `fidelity_checker.py` | 字数比 error 门；新增数字或专名；不确定表述被删 |
| `diff_reporter.py` | 字级审阅包：Markdown、HTML、Word 修订 |
| `filler_scan.py` | 提示语气词与重复残留，不改写 |
| `package_review.py` | 拼接 `output/整理稿.md` 与 `⚠` 待核对清单 |
| `run_pipeline.py` | 编排 `prep` 与 `check` |
| `report.py` | 一页式质检总览 |

两份契约由方针师填写、由整理者重读：`edit_spec.md`（人读方针，I–VIII 段）与 `term_lock.md`
（语气画像、开关、唯一写法的术语表、存真红线）。标记约定——`〔…〕` 表意义级改动、`⚠` 表待核对、
`【问】` 表采访人实质提问——统一定义在
[`shared-standards.md`](oral-history-master/references/shared-standards.md)。

## 📦 审阅包

| 产物 | 内容 |
|---|---|
| `output/整理稿.md` | 清洁阅读版：剥掉 `〔…〕` 说明，保留 `⚠`，按文类带交付提醒 |
| `review/对照稿.md` | 逐段字级 diff，附原始与整理全文 |
| `review/审阅稿.html` | 浏览器审阅页，Word 式红删绿增，可切换原文 / 整理 |
| `review/审阅稿.docx` | Word / WPS 修订，可逐条接受或拒绝 |
| `review/待核对清单.md` | 所有 `⚠`，带块号与上下文 |
| `review/一致性报告.md` | 术语变体残留、说话人标签、标记统计 |
| `review/忠实度报告.md` | 逐块字数比，以及疑似捏造或伪造确定性的信号 |
| `review/语气词残留.md` | 疑似未清的语气词与重复（提示门，非硬门） |
| `review/质检总览.md` | 一页看板，汇总进度、一致性、忠实度、`⚠` 与交付判定 |

这些报告都是启发式信号：它们把可疑材料提交人工复核，不替代复核。HTML 与 Word 中的修订来自
真实 diff，审阅者可逐条接受或拒绝。

## 📁 仓库结构

| 路径 | 内容 |
|---|---|
| `oral-history-master/` | Pass 1 Skill：`SKILL.md`、角色、脚本、模板、工作流、demo |
| `oral-history-master/scripts/` | 13 个 Python 模块：11 个 CLI 工具，加 `config.py` 与 `review_diff.py` |
| `oral-history-master/references/` | 方法论、方针师、整理者、范例库、共享标准 |
| `oral-history-master/templates/` | `edit_spec_reference.md`、`term_lock_reference.md` |
| `oral-history-master/workflows/` | `resume-execute.md`（长访谈续跑）、`pass2-bookify.md`（Pass 2） |
| `oral-history-master/projects/demo/` | 合成端到端样例，含产物与审阅报告 |
| `oral-history-quality-guard/` | 七维对抗式忠实度审计 |
| `docs/reference.md` | 流水线、契约、A/B/C/D、文献谱系、QA 与排障参考 |
| `QUICKSTART.md`、`CONTRIBUTING-methodology.md`、`FEEDBACK.md` | 上手指南、方法论贡献指南、反馈渠道 |
| `.github/workflows/test.yml` | CI：Python 3.9 与 3.12 上的 `py_compile`、unittest、demo smoke |

详细文档（docs/*）当前以英文为主。

## 🛠️ 开发

```sh
make test     # cd oral-history-master && python3 -m unittest discover tests -v
make lint     # 对 scripts 与 tests 跑 py_compile
make smoke    # 对 projects/demo 跑确定性 check，并断言审阅包存在
```

测试套件共 24 个 `unittest` 用例，覆盖 `term_lock` 解析、数字归一与分块边界、说话人识别、
忠实度启发式、字级 diff、语气词扫描与按文类的交付横幅。GitHub Actions 在 Python 3.9 与 3.12 上
运行同样的检查，并断言 demo HTML 含 `<del>` / `<ins>`、Word 文档含 `<w:del` / `<w:ins>`。
改脚本后应保持 `make test` 与 `make smoke` 通过。

## 🧭 范围、限制与待办

本项目提供 Pass 1 整理流水线与确定性检查，不声明发表质量或已实测的准确率。已知边界：

| 边界 | 具体表现 |
|---|---|
| 机械检查只是启发式 | 字数比、新增数字或专名、不确定表述被删都只是「标记可疑」；存在误报与漏报，最终忠实度由人或审计角色判断 |
| 质量受范例约束 | 仓库内置范例为合成示例；真实材料上的质量取决于是否用真实「原始—整理」范例对校准 |
| 验证有限 | 仓库说明：最疑难文本段落与十万字级长程一致性仍待系统评测 |
| 不做 ASR | 输入必须是已转写文本；工具不处理音频 |
| 只做 Pass 1 | 发表级书面化属于 Pass 2，须在签字后另起流程 |
| 不替代人工审定 | 口述史整理稿须受访人审阅签字；播客稿须主持或嘉宾核对事实 |

仓库中明确列出的待办：

- [ ] 在留出的已发表访谈上做验证，将输出与学者发表版比对（流程见
      [`CONTRIBUTING-methodology.md`](CONTRIBUTING-methodology.md) Phase 4）
- [ ] 用真实、脱敏的「原始—整理」范例对替换现有合成范例
- [ ] 系统评测最疑难段落，以及十万字以上规模的长程一致性

## 🤝 参与贡献

方法论贡献与工程修复都欢迎。提交 PR 前请：

1. 运行 `make test`、`make lint`、`make smoke`；
2. 一条规则只陈述一个事实，优先补对照范例而不是堆更多说明文字；
3. 按 [`CONTRIBUTING-methodology.md`](CONTRIBUTING-methodology.md) 的三类产物归档：规则进
   `methodology.md`，范例进 `examples.md`，书面化规则进 `pass2-bookify.md`。

> [!WARNING]
> 这是公开仓库。绝不要在 issue 或 PR 中粘贴真实访谈内容——请用编造或脱敏片段，或只描述现象。
> Issue 模板与需要提供的信息见 [`FEEDBACK.md`](FEEDBACK.md)。

如果这套工具对你有帮助，欢迎点个 ⭐。

## 📄 许可证与署名

本项目以 [MIT License](LICENSE) 发布。版权归 Zhongyue Lin，2026。本仓库不包含 `NOTICE` 文件，
也不包含第三方许可证文本。

本工具为共创成果：方法论与文献谱系由口述史研究者
[**Kelvin（中国科学技术大学 科技史）· @InsightHist**](https://github.com/InsightHist) 梳理并提供
实测反馈；多角色流水线、一致性与忠实度机制及工程实现由
[**LeoLin990405**](https://github.com/LeoLin990405) 完成。

在研究或工作中使用本工具，建议引用：

```text
口述访谈文字处理工具（oral-interview-transcription-skill）.
方法论：Kelvin（@InsightHist，中国科学技术大学 科技史）；工程实现：LeoLin990405. 2026.
https://github.com/LeoLin990405/oral-interview-transcription-skill
```

## ⭐ Star 历史

<div align="center">

<a href="https://star-history.com/#LeoLin990405/oral-interview-transcription-skill&Date">
  <img src="https://api.star-history.com/svg?repos=LeoLin990405/oral-interview-transcription-skill&type=Date" alt="Star history" width="640">
</a>

</div>
