# project-construction-skill

三段式项目建设方案生成 Skill。串联"网络资料爬取整理 → 需求分析诊断 → 项目建设方案输出"全流程，适用于农村综合性改革试点、乡村振兴、智慧农业、数字乡村等政府项目。

## 触发词

项目建设方案、农村综合性改革、试点试验、乡村振兴方案、智慧农业方案。

## 输入参数

| 参数 | 必填 | 说明 |
|------|------|------|
| project_name | 是 | 项目名称 |
| scope | 是 | 建设范围（覆盖区域） |
| directions | 是 | 重点建设方向列表（名称+简要描述） |
| policy_keywords | 否 | 政策检索关键词（默认取 directions 核心词） |
| output_format | 否 | 输出格式（默认 Markdown，可选 HTML） |

## 三阶段流程

```
Stage 1: 网络资料爬取整理
    ↓ 产出：政策背景资料包、地方基础资料包、同类案例库、需求资料清单
Stage 2: 需求分析与问题诊断
    ↓ 产出：各方向需求分析报告、问题诊断矩阵、建设必要性论证、可行性分析
Stage 3: 项目建设方案输出
    ↓ 产出：总体目标、建设内容、功能架构、实施路径、阶段安排、运营保障、预期成效、风险建议
```

**硬约束**：Stage 2 必须消费 Stage 1 的产出，Stage 3 必须消费 Stage 2 的产出。阶段产出缺失时不得跳过依赖。

## 已验证案例

- 广西柳州市鱼峰区农村综合性改革试点试验项目（2026-07）：覆盖白沙镇、里雍镇10个行政村，四个建设方向，输出完整建设方案。

## 安装方式

```bash
git clone https://github.com/chenke26/project-construction-skill.git
cp SKILL.md <你的 skills 目录>/project-construction-skill/SKILL.md
```

或直接复制 SKILL.md 到 WorkBuddy 用户级 skills 目录 `~/.workbuddy/skills/project-construction-skill/`。

## 质量门禁

- 所有数据来源可追溯，标注 URL
- 资料不足处标注"待核实"，未编造任何数据
- 各建设方向均覆盖完整分析
- 方案结构完整，八个章节无遗漏
- 量化指标有依据或标注为"目标值"
