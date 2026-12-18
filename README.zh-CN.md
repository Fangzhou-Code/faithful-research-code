# Faithful Research Code

[English](README.md) | [简体中文](README.zh-CN.md)

这个 Codex 技能用于编写便于逐行检查的科研脚本、核对实验方法和复现论文结果。完整规则见 [SKILL.md](faithful-research-code/SKILL.md)。

## 日常科研

```text
$faithful-research-code 请读取两张 Excel 表，按企业和年份合并，计算各年的均值，保留便于检查的中间表。
```

- **按研究顺序写代码。** 数据分析采用接近 Stata do-file 的线性脚本风格。用简短中文注释标记主要步骤，按需保留中间变量。简单的 `read_excel`、`merge`、`rename` 等调用尽量写在一行，能读懂就不强制按 79 或 88 个字符换行。
- **局部修改。** 一次性操作直接写。重复逻辑或独立复杂算法可以提取成函数，重复实验保留循环，复杂模型和多阶段流程按需拆分模块。沿用已有项目的合理结构。
- **遇错即停。** 保留清楚的原生报错，关闭科研请求的隐式重试。不擅自跳过样本、更换设备或模型、填入默认值。保留认证、访问控制、数据保护和资源限制。
- **重点检查可能悄悄改变结论的问题。** 例如合并成功后，重复键仍可能导致观测数量膨胀。如果研究要求一一对应，就检查键的唯一性。按任务核对数据划分、公式和统计分母。只追问影响当前工作的未决研究选择。

## 运行实验

用户授权运行后，短时间、低成本实验直接正式运行。耗时或昂贵的实验在可行时优先用少量有代表性的真实数据试跑一次。试跑输出单独保存，通过后按原方案正式运行。

优先使用实际输出和现有检查。除非用户或实验协议有明确要求，默认不为假想异常创建测试脚本、模拟数据、注入故障或运行整套回归测试。发生错误时，定位实际原因并验证受影响的步骤。需求完成且相关检查通过后停止扩展，简要说明运行情况和结论的适用范围。

## 适用任务

- `EXACT_REPRODUCTION`：按指定来源复现论文结果；
- `SPEC_IMPLEMENTATION`：实现给定公式、算法或实验协议；
- `ADAPTATION`：在保留指定组成部分的同时进行明确授权的修改；
- `ABLATION`：只改变一个声明的科学因素；
- `AUDIT`：审查现有代码是否偏离科研方法。

普通 Web 开发、生产服务重构、认证安全和纯文档编辑不应触发本 Skill。

## 核心工作流

根据研究任务确定需要哪些证据。修改一个函数或实现一条公式，无需新建需求文档、绘制流程图、重写 README 或启动监控服务。

- 复杂新课题需要长期记录时，优先沿用现有研究方案，也可参考 [idea 模板](faithful-research-code/assets/research-idea-template.md)，把研究决定关联到实现和必要检查。
- 审查任务默认只读。日常开发由执行者自查，只有用户明确要求时才安排独立智能体审查或复审。详见[审查规范](faithful-research-code/references/idea-and-review.md)。
- 正式复现论文、比较实验、严格审计或发布成果时，按目标选用[科研代码规范](faithful-research-code/references/code-generation-contract.md)中的相关要求。

### 1. 研究方法和实验协议

论文、补充材料、参考实现或用户要求之间存在实质冲突时，先澄清影响结论的选择。其他独立工作可以继续。

### 2. 实验流程记录

正式复现时，将关键输入、数据变换和选择规则关联到实际代码、输出与验证证据，并说明有实质影响的差异。流程图按需绘制。

### 3. 论文主张到结果的追踪

每个主要结论、结果表格和结果图需要映射到：

```text
论文主张
  -> 精确命令
  -> 冻结配置
  -> 数据/模型/评估器版本与哈希
  -> seeds 与运行记录
  -> 原始输出
  -> 聚合或绘图代码
  -> 期望结果与容差
  -> 实际执行状态
```

报告值不得手工复制到表格或图片中。

### 4. 调参、统计与基线公平性

正式比较实验应在评估前明确适用的条件。

- 超参数搜索空间、方法和预算；
- 验证集和测试集访问边界；
- checkpoint、阈值和最优配置选择规则；
- 实验单位、seed、运行次数和估计量；
- 不确定性、失败运行和统计分母；
- 基线的数据、调参预算、算力、选择规则和评估器差异。

### 5. Reviewer-ready Artifact

当任务面向论文发布、公开仓库或 Artifact Evaluation 时，Skill 还会要求：

- 冻结代码版本与环境；
- 区分 smoke test 和完整复现；
- 每项主张对应可执行命令；
- 数据、模型、许可证和访问限制；
- 时间、GPU/CPU、内存、存储、网络和外部服务成本；
- 匿名审稿版与正式归档版的发布状态；
- 已知限制和适用的伦理、隐私或 AI 使用披露。

这些发布要求不会强制施加到单个公式或局部确定性实现上。

## 安装

### 使用 Codex Skill Installer

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo Fangzhou-Code/faithful-research-code \
  --path faithful-research-code
```

安装器遇到同名技能时会停止。重新安装前请先备份原目录。远程连接同一台主机可直接使用该主机的版本，其他主机上独立安装的副本需要分别更新。

### 手动安装

```bash
git clone https://github.com/Fangzhou-Code/faithful-research-code.git
cp -R faithful-research-code/faithful-research-code ~/.codex/skills/
```

安装后，在下一次 Codex 对话中使用：

```text
$faithful-research-code 请按照论文公式和补充材料实现主实验，并禁止未经授权的语义回退。
```

## 使用示例

### 论文复现

```text
$faithful-research-code 请用论文和补充材料复现主实验，把各项结果关联到对应命令和原始输出，指出尚未解决的来源冲突。
```

### 消融实验

```text
$faithful-research-code 请仅移除辅助损失，保持其他科研因素不变，分别说明主实验和消融实验的运行方法。
```

### 代码审计

```text
$faithful-research-code 请只读检查训练流程中的样本丢弃、裁剪、检查点回退、后端切换与统计分母变化。
```

## 项目文档

使用方法发生变化、用户明确要求或任务涉及正式交付时，再更新项目 README。局部修改只更新相关说明。完整发布可参考[科研 README 模板](faithful-research-code/assets/research-readme-template.md)，区分主实验和消融实验，说明参数用途、结果来源和实际验证情况。所有结论须有代码或实验依据。

## Python 语义回退审计器

仅在专项审计或正式复现、发布确有需要时使用。日常修改 Python 文件后无需自动扫描。先确认提示是否影响研究结果，再决定是否改动。全面审查时可用 `--min-severity low` 纳入低等级提示。

审计器覆盖 SDK 默认重试（RF504）、重试配置（RF505）、并发（RF601）、异常结果化（RF602）、分位数方法（RF701）、线程环境顺序（RF702）检查；RF501 重试提示为高等级。按作用域跟踪导入别名与局部绑定，函数内部导入和参数不会覆盖外层绑定。函数体中的导入不被当作模块已经执行的导入；无法确定的执行顺序需核查，不做跨模块数据流证明。不存在的路径、空扫描返回错误。

对于 NumPy 分位数函数，RF701 识别 `method=` 或第六个位置参数；第五个参数是 `overwrite_input`。动态展开参数会提示核查，不被直接视为已经指定分位数方法。

仓库附带一个辅助审计器：

```bash
python faithful-research-code/scripts/audit_semantic_fallbacks.py \
  path/to/changed_code \
  --min-severity medium --fail-on medium
```

JSON 审计轨迹：

```bash
python faithful-research-code/scripts/audit_semantic_fallbacks.py \
  path/to/changed_code \
  --json
```

来源明确授权的操作可以使用带理由的抑制标记：

```python
# research-fidelity: allow=RF301 reason="Equation 4 requires clipping before reduction"
value = value.clip(-1, 1)
```

JSON 报告保留被抑制的提示。配置文件或其他语言的处理步骤可能影响结果时，需另行核对相关部分。

## 精简输出与实时流程图

复用已有实现的原则参考了 [Ponytail](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md)，无需安装额外插件。

日常优先使用终端输出。用户要求或复杂方法需要辅助说明时再画流程图。只有用户要求监控时才启动查看器。需要跟踪大模型用量时，按[用量接入规范](faithful-research-code/references/usage-dashboard.md)记录真实请求，无法观测的用量标为未知。

### 面板样例

下图使用模拟事件和模拟 Token 数量，展示同时运行的主实验与消融实验，未调用外部模型。界面语言可选择 `--lang zh-CN` 或 `--lang en`。

![使用模拟数据的科研流程与用量监控面板](faithful-research-code/assets/dashboard-example.zh-CN.jpg)

需要 Python 3.11+。先将 [示例计划](faithful-research-code/assets/progress-plan.example.json) 改成项目实际阶段，再运行：

```bash
python faithful-research-code/scripts/research_progress.py init runs/progress-001 --plan project-plan.json
python faithful-research-code/scripts/research_progress.py serve runs/progress-001 --lang zh-CN
```

打开终端打印的本地地址。生成过程用 `event` 写入真实状态；生成的实验代码用 `stage()` 包裹实际工作。完整接口和限制见 [进度与输出规范](faithful-research-code/references/progress-and-output.md)。原始报错和中间产物仍由科研管线保留，进度日志只记录异常类型。聊天 Mermaid 是快照；进程被强杀后仅有最后已知状态，查看器不虚构进度或成功。

HTML 每秒检查轻量状态接口，流程图与 Token 面板在阶段转换或显式批次/轮次进度事件发生时更新；请求失败、监督器观察状态变化也会触发更新。并发分支保持各自状态。成功请求的用量仍逐条即时写入日志，在下一个展示边界更新到面板；新打开页面会显示最新记录状态。

持久记录进程和查看器在首次重建后只处理新增事件，使用请求 ID 索引及增量用量汇总，避免每次写入或查询都从头回放历史。完整日志仍保留，供审计和独立重建。写入结果不明时保留写入锁，即使缓存被驱逐或进程重启也不能继续该运行；不自动重发或修复日志。

并发工作进程须通过 `collect --endpoint <private-endpoint.json>` 启动的统一记录端提交事件，使用 `event --collector` 或 `stage(..., collector=...)`。记录端串行落盘，不串行执行科研任务，不自动重试、不代替实验调度器取消进程。条件分支须预声明 `condition`，汇合时可接受的未执行依赖须列入 `optional_dependencies`。已知工作总量可用 `total` 和 `update --completed N` 展示真实计数。

审计器需要 Python 3.11+，支持 `--config resolved.json resolved.toml` 检查配置中的重试和并发策略；JSON 报告明确列出尚未验证的动态配置、实际 SDK 行为等范围。YAML 和可执行配置须先由实际启动器导出解析结果，不能靠静态扫描宣称全部验证通过。

## 仓库结构

```text
.
├── README.md
├── README.zh-CN.md
├── VALIDATION.zh-CN.md
└── faithful-research-code/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── assets/research-idea-template.md
    ├── assets/research-readme-template.md
    ├── assets/progress-plan.example.json
    ├── assets/execution-plan.example.json
    ├── assets/dashboard-example.en.jpg
    ├── assets/dashboard-example.zh-CN.jpg
    ├── assets/behavior-eval/
    ├── references/code-generation-contract.md
    ├── references/idea-and-review.md
    ├── references/progress-and-output.md
    ├── references/usage-dashboard.md
    ├── references/runtime-verification.md
    ├── scripts/audit_semantic_fallbacks.py
    ├── scripts/research_progress.py
    ├── scripts/run_research_workflow.py
    ├── scripts/evaluate_behavior.py
    └── tests/
```

README 和可选的验证记录位于 GitHub 仓库根目录，不属于实际安装的 Skill 包。

## 验证

以下工具用于维护技能或开展[专项运行验证](faithful-research-code/references/runtime-verification.md)。日常实验无需预先运行这些工具。

- `scripts/run_research_workflow.py` 执行明确的本地命令依赖图，监督直接子进程，处理失败、超时、取消与心跳，保存日志和校验清单。它是可选工具；已有合适调度器的项目无需重复引入。
- `scripts/evaluate_behavior.py` 对不同来源的候选模块运行同一套科研行为检查，保留 PASS/FAIL/TIMEOUT、代码哈希和日志。PASS 必须同时满足退出码为零、全部八项检查的完成凭据，以及正确的正式报告；提前退出或跳过检查不能通过。固定提示及参考候选位于 `assets/behavior-eval/`；参考候选只用于验证评测工具，不是新的跨模型证据。

评估器在执行前保存候选和测试源码快照，校验候选快照哈希后，用 `compile`/`exec` 直接执行该份源码，避免读取候选的旧字节码。即使原始源码在评估期间发生变化，报告哈希仍对应保存的快照。导入的辅助模块及依赖仍需另行固定版本。

可执行的本地示例（只验证命令流程，不代表科研复现）：

```bash
python faithful-research-code/scripts/run_research_workflow.py faithful-research-code/assets/execution-plan.example.json runs/local-example
python faithful-research-code/scripts/research_progress.py serve runs/local-example --lang zh-CN
```

运行器要求显式声明 `direct_children_only`，不适用于嵌套多进程、远程任务或脱离管理的守护进程。失败运行没有 `RUN_COMPLETE.json`，部分产物不得进入正式统计；该凭据本身也不代表科学结论正确。

运行单元测试：

```bash
python3 -m unittest discover \
  -s faithful-research-code/tests \
  -p 'test_*.py'
```

[2026 年 9 月 20 日的验证记录](VALIDATION.zh-CN.md)保留了当时的测试结果和模拟面板检查情况。

触发样例测试不代表实际模型的触发准确率或科研生成能力已完成评测；模拟用量和本地测试也不构成真实服务或论文复现结果。

## 局限

- 审计器覆盖 Python AST 与显式传入的 JSON/TOML 配置，仍不能证明动态跨模块行为或真实请求次数；
- Skill 无法替代论文作者对未知协议的确认；
- 测试通过不等同于论文数值复现；
- 作者自行运行不能声明为独立第三方复现；
- 不同会议的匿名、伦理和 Artifact 政策仍应以目标会议当期规则为准。

## 许可证

当前发布目录尚未包含许可证文件。在选择开源许可证前，默认著作权规则仍然适用。
