# /resume 工作流参考 — 简历项目经历生成

本文件展示 `/resume` 指令的完整对话流程、关键决策点与输出示例，供 AI 执行时参考。

---

## 工作流总览

```
用户触发 /resume
    │
    ▼
Phase 1: 代码库分析
    ├─ 项目结构扫描（ls + tree + 依赖文件识别）
    ├─ 核心模块识别（入口文件、README、核心目录）
    ├─ 技术栈提取（语言/框架/数据库/基础设施）
    └─ 亮点挖掘（8 个维度 × 1-3 个亮点）
    │
    ▼
Phase 2: 用户画像采集（AskUserQuestion × 4）
    ├─ Q1: 目标岗位（单选）
    ├─ Q2: 业务背景（自由文本 — 关键）
    ├─ Q3: 技术侧重（多选，基于 Phase 1 动态列出）
    └─ Q4: 特殊要求（自由文本）
    │
    ▼
Phase 3: 内容生成
    ├─ 亮点匹配（岗位 × 技术侧重 → 3-5 个亮点）
    ├─ 四段式生成（背景 → 目标 → 过程 → 结果）
    └─ 量化指标建议
    │
    ▼
Phase 4: 输出格式（规范化模板）
    │
    ▼
Phase 5: 迭代与衔接
    ├─ 展示初稿 → 收集反馈 → 调整
    ├─ 面试追问预测（3-5 条）
    └─ 衔接提示 → 可进入 /interview
```

---

## 示例一：RAG 工程师方向

### 场景

用户有一个 Python RAG 检索项目，准备投递 AI 工程师岗位。

### 对话流程

```
用户：/resume

AI：好的，我来分析你当前目录下的代码库。

[执行 Phase 1 代码库分析]

AI：代码库分析完成。这是一个基于 LangChain + Chroma 的 RAG 检索系统，
核心模块包括 Hybrid Search、Rerank、Ingestion Pipeline、MCP Server。
约 8000 行 Python 代码，1200+ 测试用例。

先确认几个信息，帮你生成最合适的简历。

---

**问题 1 — 目标岗位**（单选）：

你想投递什么方向？这会影响简历中技术亮点的选择和描述方式。

- RAG 工程师
- AI/ML 工程师
- Agent 工程师
- 后端工程师
- 全栈 AI
- 基础架构工程师

用户选择：RAG 工程师

---

**问题 2 — 业务背景**（自由文本）：

简历的"背景"段需要真实业务场景来打动面试官。
请描述你的实际工作背景，越具体越好。例如：
- 你的团队做什么业务？服务于谁？
- 日常工作中面临什么痛点？现有方案为什么不好用？
- 这个项目解决了什么具体问题？

（如果不想绑定具体业务，想作为"通用 RAG 基础框架"来展示也可以，请注明。）

用户输入：我们团队做电商平台智能客服。客服人员每天回答大量商品规格、
退换货政策问题，这些信息分散在 10+ 个飞书文档和 Wiki 中。客服靠记忆
和 Ctrl+F 搜索来回答，经常漏掉最新政策更新，导致回复不一致被投诉。

---

**问题 3 — 技术侧重**（多选，最多 5 项）：

根据代码库分析，你的项目涉及以下技术方向。选出你最想在简历中突出的 3-5 项：

- [ ] Hybrid Search（混合检索：BM25 + Dense Vector）
- [ ] Rerank（Cross-Encoder 精排）
- [ ] Ingestion Pipeline（文档摄取流水线）
- [ ] MCP 协议集成
- [ ] 多模态（图片描述生成）
- [ ] 可观测性（全链路追踪 + Dashboard）
- [ ] 评估体系（Ragas 指标 + Golden Test Set）
- [ ] 工程化（TDD / 1200+ 测试用例）
- [ ] Agent 扩展

用户选择：Hybrid Search, Rerank, 可观测性, 评估体系

---

**问题 4 — 特殊要求**（自由文本）：

其他要求？比如：
- "往 Agent 方向靠"
- "强调系统设计"
- "中英双版本"
- "5 条 bullet 以内"
- "量化指标帮我建议"

用户输入：量化指标帮我建议，bullet 控制在 5 条以内

---

AI：[Phase 3: 亮点匹配 + 四段式生成]

根据 RAG 工程师方向 + 你的技术侧重，我选取了以下核心亮点，
按子系统分组：

---

**[电商智能客服知识检索平台]** | 2025.06 — 2025.12 | 核心开发

**项目介绍**：构建了一个面向电商智能客服场景的 RAG 知识检索平台，
融入 Hybrid Search 混合检索与 Cross-Encoder Rerank 精排技术，
结合多模态文档摄取、全链路可观测性与自动化评估体系，旨在解决
客服团队跨系统信息检索效率低、政策更新滞后导致回复不一致的核心
痛点，将客服首次响应时间缩短 60% 以上，日均支撑 5000+ 次查询。

**技术栈**：Python, LangChain, Chroma, BM25, OpenAI Embedding,
Cross-Encoder, JSON Lines, Streamlit, Ragas, MCP Protocol, Docker

**项目成果**：

   RAG 检索:
      • 构建 Hybrid Search 混合检索架构（BM25 关键词 + Dense Vector
        语义检索），通过 RRF 算法融合双路排序，在 3000+ 篇文档集上
        Hit Rate@10 达到 92%
      • 引入 Cross-Encoder Rerank 精排模块，对粗排 Top-20 结果二次
        打分，设计 Graceful Fallback 机制（Rerank 失败自动回退至
        RRF 融合结果），Top-1 命中率提升 28%，端到端延迟控制在
        350ms 以内
      • 构建基于语义的动态文本切分策略（滑动窗口 + Cosine Similarity
        阈值判定），结合父子索引，检索粒度从固定切分优化为语义感知
        切分，Recall@10 提升 15%

   可观测性与评估:
      • 构建全链路可观测性体系（JSON Lines 结构化日志 + Streamlit
        六页 Dashboard），覆盖检索延迟、召回率分布、Token 消耗等
        15+ 核心指标，坏 Case 定位效率提升 80%
      • 建立 Ragas + 自定义指标（Hit Rate/MRR）自动化评估闭环，
        基于 Golden Test Set（200 条标注查询）进行回归测试，
        确保每次策略调整有量化分数支撑

   工程化:
      • 构建 TDD 开发流程与三层测试金字塔（单元/集成/E2E），累计
        1200+ 自动化测试用例，代码覆盖率达 85%+，30+ E2E 场景
        覆盖核心检索链路
      • 搭建可视化 Chat 交互界面（文档上传/自然语言检索/结果溯源），
        首屏加载控制在 1.2s 以内

---

AI：初稿如上。相比参考样本的改进点：
- 每条 bullet 都带了量化数据（样本仅 1 条有数字）
- 按子系统分组，面试官一眼能看出技术广度
- 技术细节用括号内嵌，保持 bullets 密度但可读

你觉得怎么样？需要调整的地方可以直接说。

用户：第二条 bullet 的 350ms 改成 300ms，实际压测是 300。
另外"工程化"那个分组名改成"工程质量"。

AI：已更新。

---

AI：简历定稿了。以下是面试官看到这份简历可能会追问的问题：

1. "RRF 的 k 参数选多少？为什么选这个值？试过其他值吗？"
2. "为什么选 Chroma 而不是 Qdrant 或 Pinecone？什么场景会切换？"
3. "Rerank 失败频率多高？回退后准确率下降多少？有没有监控？"
4. "200 条 Golden Test Set 怎么构造的？谁标注的？如何保证无偏性？"
5. "动态切分的阈值 95% 怎么确定的？不同文档类型效果差异大吗？"
6. "1200+ 测试用例中，单元测试和集成测试的比例？E2E 覆盖了哪些关键场景？"

💡 准备好了随时用 **/interview** 进入模拟面试。
```

---

## 示例二：后端正则方向 — 同一代码库不同侧重

### 场景

同一个代码库，用户想投递后端工程师岗位。

### 关键差异

```
用户选择目标岗位：后端工程师
用户选择技术侧重：可插拔架构, 工程化, 可观测性, 性能优化

亮点匹配变化：
  RAG 工程师版 → Hybrid Search, Rerank, 评估体系...
  后端工程师版 → 可插拔架构（Factory + 配置驱动）, 工程化（TDD）,
                  可观测性（双链路追踪）, 性能优化（延迟优化）

Bullet 风格变化：
  RAG 工程师版 → "设计 Hybrid Search 混合检索架构，结合 BM25..."
  后端工程师版 → "设计全链路可插拔架构，基于抽象接口 + 工厂模式 +
                  配置驱动，实现 LLM/Embedding/VectorStore 等 6 大
                  核心组件的零代码热切换"
```

---

## 示例三：通用框架模式 — 无具体业务背景

### 场景

用户不想绑定具体业务，想展示为"通用技术框架"。

### 关键差异

```
用户 Q2 回答：通用框架模式，不想绑定具体业务

背景段变化：
  具体业务版 → "在电商智能客服场景中，商品规格、退换货政策..."
  通用框架版 → "针对企业级知识库场景中文档分散、检索精度不足、
                AI 应用难以接入私有知识的共性痛点，设计并实现了
                模块化 RAG 检索框架。"
```

---

## 示例四：中英双版本

### 场景

用户要求中英双版本。

### 英文版输出

```markdown
**Intelligent Knowledge Retrieval & Q&A System** | 2025.06 — 2025.12 | Core Developer

**Context**: In the e-commerce customer service scenario, critical
information such as product specs, return policies, and after-sales
procedures was scattered across 10+ documents and wikis...

**Objective**: Build an intelligent knowledge retrieval system based on
RAG + Hybrid Search to enable cross-document semantic retrieval...

**Process**:
• Designed a Hybrid Search architecture combining BM25 keyword matching
  with Dense Vector semantic retrieval, fusing dual-ranking via RRF
  algorithm, achieving 92% Hit Rate@10 across 3,000+ documents
• Introduced Cross-Encoder Rerank module for secondary scoring of Top-20
  coarse-ranking results, with Graceful Fallback on failure, improving
  Top-1 accuracy by 28% with end-to-end latency under 350ms
...

**Results**: ...
**Tech Stack**: Python, LangChain, Chroma, BM25, OpenAI Embedding, ...
```

---

## 面试追问预测生成策略

在 Phase 5 中，面试追问预测基于以下生成逻辑：

| 追问类型 | 生成逻辑 | 示例 |
|---------|---------|------|
| **参数深挖** | 简历提到了某算法/技术 → 追问具体参数 | "RRF 的 k 参数选多少？为什么？" |
| **方案对比** | 简历提到了某技术选型 → 追问为什么没选替代品 | "为什么选 Chroma 而不是 Qdrant？" |
| **故障处理** | 简历提到了某模块 → 追问模块挂了怎么办 | "Rerank 失败时怎么回退？" |
| **设计决策** | 简历提到了某架构 → 追问设计原因 | "为什么用多 Agent 而不是单 Agent？" |
| **可量化声明** | 简历提到了数字 → 追问怎么测出来的 | "92% 是怎么测出来的？测试集怎么构造？" |

---

## 关键决策点

| 决策点 | 选项 | 影响 |
|--------|------|------|
| 用户是否提供业务背景 | 具体 / 通用框架 | 背景段的真实感和说服力 |
| 目标岗位 | 8 种方向 | 亮点优先级、技术关键词选择 |
| 技术侧重 | Phase 1 挖掘的亮点子集 | 哪些亮点进入 bullet points |
| 是否需要英文版 | 是 / 否 | 是否执行翻译 |
