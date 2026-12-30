# RAG 评测实验时间线

> 企业私有文档库检索问答系统「检索链路升级」与「RAG+ReAct 混合架构改造」过程全部评测实验按时间排列的清单与演进脉络（2026-12-23 → 2026-12-24）。
> 整理时间：2026-12-24。本目录 `docs/rag_eval_reports/` 的报告按日期归档于 `YYYY-MM-DD/<报告名>/`（每份报告一个文件夹，内含原始 json / md / csv；compare 报告文件夹统一用 `{时间戳}_compare`）。同目录《RAG评测实验总结报告.md》含各实验动机、完整指标与结论。
>
> 口径说明：v1 = 80 题 / 5 文档库（MD5 `ff39e805…`）；v2 = 260 题 / 65 文档库（MD5 `a6236d6e…`，题型 fact 116 / paraphrase 61 / term 53 / longtail 30）。两口径不可混比。

## 总览

| 日期 | 事件 | 报告数 |
|---|---|---|
| 2026-12-23 | 评测集 v1 构建；P0 基线（retrieval + full） | 2 + 1 份构建 |
| 2026-12-23 | P1 格式感知分块（full + compare） | 1 + 1 |
| 2026-12-23 | P2 混合检索/精排四组 A/B（full × 4 + compare） | 4 + 1 |
| 2026-12-23 | 评测集 v2 迭代（扩库 65 份 + 260 题）；EV2 四组基线（retrieval-only × 4 + compare） | 4 + 1 |
| 2026-12-24 | P3 查询优化三组 A/B（retrieval-only × 3 + compare） | 3 + 1 |
| 2026-12-24 | P3b fuse_then_rerank 变体补测三组（retrieval-only × 3 + compare） | 3 + 1 |
| 2026-12-24 | P4 热更新收尾验证（retrieval-only × 1 + 双口径终局 compare × 2） | 1 + 2 |
| 2026-12-24 | P5 混合架构 A/B（10 简单 + 10 复杂 × 2 组 + compare） | 1 + 1 |

## 2026-12-23 · 评测集 v1 构建 + P0 基线（V1）

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| — | 评测集 v1 构建（`dataset build`） | — | 80 题 / v1（fact 31 / term 24 / longtail 25） | MD5 `ff39e805…`，人工抽查通过 |
| 09:05 | `20261223_090516_P0-baseline` | retrieval | 80 / v1 | 与 full 版数值一致（互相验证） |
| 09:41 | `20261223_094104_P0-baseline` | full | 80 / v1 | **基线口径**：doc HitRate/MRR 0.2000，Faithfulness 1.0000，AR 0.2925；格式缺口天花板 0.20（仅 txt 入库） |

## 2026-12-23 · P1 格式感知分块（V1）

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| 10:38 | `20261223_103801_P1` | full | 80 / v1 | 5 格式全入库（chunk 500/50）：doc HitRate 0.2000→**0.9250**，MRR 0.8958，AR 0.9338，Faithfulness 保持 1.0 |
| 10:38 | `20261223_103830_compare__P0-baseline__P1` | compare | — | P0 vs P1 横向对比 |

## 2026-12-23 · P2 混合检索 + 精排（四组 A/B，V1）

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| 14:08 | `20261223_140855_P2-dense-only` | full | 80 / v1 @5 | doc HitRate 0.9750（隔离"纯调大 k"效应） |
| 14:29 | `20261223_142935_P2-hybrid` | full | 80 / v1 @5 | +BM25/RRF：HitRate **1.0000** 双满分，doc MRR 0.9563 |
| 15:11 | `20261223_151144_P2-hybrid-rerank` | full | 80 / v1 @5 | +gte-rerank-v2：MRR **双满分 1.0000**，AR 0.9875（当期最优配置） |
| 15:36 | `20261223_153628_P2-legacy` | full | 80 / v1 @3 | 开关全关回退，与 P1 逐项一致（回退等价验证） |
| 15:36 | `20261223_153645_compare__P2-legacy__P2-dense-only__P2-hybrid__P2-hybrid-rerank` | compare | — | 四组横向对比 |

## 2026-12-23 · 评测集 v2 迭代 + EV2 基线

**背景**：corpus_v2 生成 60 份语料 + v1 样例合计 65 份（当前库 65 文档 / 480 chunks，与评测集 65 个源文件对齐）→ `dataset build --v2` 生成 260 题新评测集（动机：P2 在 v1 双满分天花板）。附带的 BM25 增量失效（Document import 遮蔽）与 ingest 旧快照修复已合入。评测集数据文件 MD5 `a6236d6e…`（fact 116 / paraphrase 61 / term 53 / longtail 30）。

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| 16:59 | `20261223_165959_EV2-legacy` | retrieval | 260 / v2 | doc HitRate 0.5769 / passage 0.4269（旧链路 k=3 在难集上的真实水平） |
| 17:04 | `20261223_170437_EV2-dense-only` | retrieval | 260 / v2 @5 | 0.6885 / 0.5000 |
| 17:09 | `20261223_170927_EV2-hybrid` | retrieval | 260 / v2 @5 | 0.7462 / 0.6269（召回 0.6477） |
| 17:38 | `20261223_173850_EV2-hybrid-rerank` | retrieval | 260 / v2 @5 | **0.8038 / 0.7769**，MRR 0.5724 / 0.5585，召回 0.7791——后续所有 v2 评测的对照基准 |
| 17:39 | `20261223_173919_compare__EV2-legacy__EV2-dense-only__EV2-hybrid__EV2-hybrid-rerank` | compare | — | 四组横向对比；四组单调递进，召回/排序增益可分离 |

## 2026-12-24 · P3 查询优化 A/B

**说明**：改写模型统一为对话模型 deepseek-flash，三组同批同口径；三组均无改写失败/精排降级告警。

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| 09:04 | `20261224_090418_P3-off` | retrieval | 260 / v2 | 对照组：doc 0.8038 / passage 0.7769 / doc MRR 0.5724 / passage MRR 0.5585（约 6 分钟） |
| 09:45 | `20261224_094501_P3-multi-query` | retrieval | 260 / v2 | 4 路改写 + 每路精排 + RRF：doc **0.8154**（+3 题）/ passage 0.7769（持平）/ passage MRR 0.5534（-0.0051）；成本约 22 分钟 |
| 10:12 | `20261224_101253_P3-hyde` | retrieval | 260 / v2 | 假设文档双路：doc 0.7923（-3 题）/ passage 0.7269（-13 题），全面下降（约 24 分钟） |
| 10:13 | `20261224_101326_compare__P3-off__P3-multi-query__P3-hyde` | compare | — | 三组对比；**决策 mode=off**（multi_query 仅文档级小幅召回收益、片段排序下降且成本高；hyde 负收益） |

## 2026-12-24 · P3b fuse_then_rerank 变体补测

**背景**：实现 `fuse_then_rerank` 变体（`RerankRetriever(QueryEnhancer(HybridRetriever))`，融合后统一精排）+ `multi-query-fuse` preset + 配置项（默认 false）+ 单测 2 例，全量回归 417 passed。动机：验证 multi_query 的排序波动是否由「每路精排→末端 RRF」的链路顺序造成。
**说明**：三组同批（改写模型 deepseek-flash，与 P3 组同口径），无失败/降级告警；`P3b-multi-query` 与 `P3b-multi-query-fuse` 并行执行；`P3b-multi-query` 与 `P3-multi-query` 为同配置的两次独立运行，可作重复性参照。

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| 13:42 | `20261224_134232_P3b-off` | retrieval | 260 / v2 | 对照组：与 P3-off 并行独立运行，七项总体指标与分题型指标逐项一致（0.8038/0.7769/0.5724/0.5585） |
| 14:11 | `20261224_141147_P3b-multi-query` | retrieval | 260 / v2 | 每路精排 + 末端 RRF：doc 0.8115（+2 题）/ passage 0.7731（-1 题）/ doc MRR 0.5846（+0.0122） |
| 14:36 | `20261224_143647_P3b-multi-query-fuse` | retrieval | 260 / v2 | 融合后统一精排：doc 0.8077（+1 题）/ passage 0.7808（+1 题）/ doc MRR 0.5740——相对每路精排 doc MRR -0.0106，无净收益 |
| 14:37 | `20261224_143722_compare__P3-off__P3-multi-query__P3b-off__P3b-multi-query__P3b-multi-query-fuse` | compare | — | 五组对比；**决策 fuse_then_rerank=false，链路顺序非 P3 波动主因；multi-query 同配置两次运行差 1~2 题/0.01 MRR，属改写随机性** |

## 2026-12-24 · P4 热更新收尾验证

**背景**：P4 为开发收官——settings API 扩展读写 `retrieval_config.yml` 全参数 + 注册表单例线程安全重建 + 审计日志；`rag_summarize` 引用合并（tuple 返回、citations 同源、section_path/页码）；前端设置页「检索增强」区块 + ChatView 引用增强；单测全量回归 432 passed。接口级热更新验证（PUT `hybrid.bm25Topn` 20→15→20 不重启即时生效，验证后配置还原）。

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| 15:11 | `20261224_151124_P4` | retrieval | 260 / v2 | 文件配置直组（无 preset）：doc 0.8038 / passage 0.7769 / doc MRR 0.5726 / passage MRR 0.5587 / prec 0.3092 / 0.1585 / recall 0.7791——命中类、Precision、Recall 五项与 P3-off 逐项一致，MRR 尾数差 0.0002（4 题相邻名次抖动），工程改造零回归 + 热更新重建等价 |
| 15:12 | `20261224_151233_compare__P0-baseline__P1__P2-legacy__P2-dense-only__P2-hybrid__P2-hybrid-rerank` | compare | — | v1 口径终局总对比（P0 0.2000 → P2-hybrid-rerank 双满分） |
| 15:12 | `20261224_151236_compare__EV2-legacy__EV2-dense-only__EV2-hybrid__EV2-hybrid-rerank__P3-off__P4` | compare | — | v2 口径终局总对比（EV2 四组 + P3-off + P4）；P0→P4 全阶段收官 |

## 2026-12-24 · P5 混合架构 A/B

**背景**：P5 落地窄规则路由 + 极简 ReAct（3 轮工具 + 1 次收尾总结）+ `rag_search`/`compare_calc` 工具 + trace + 降级 + A/B runner；复杂集采用「v2 严格扫描 0 道 + 同语料人工补充 20 道」（取前 10 题）；新增单测 68 例，全量回归 500 passed。

| 时间 | 报告 | 模式 | 题数/口径 | 关键结果 |
|---|---|---|---|---|
| 16:43 | `20261224_164307_AB-10x10` | full A/B | 10 简单 + 10 复杂 / v2 + 补充集 | A（全直调）正确率 0.7000（简单）/ 0.4500（复杂）；B（路由混合）0.7500 / **0.8000**；复杂任务完成率 50%→**90%**、片段命中 90%→100%、AR 0.82→**0.97**；B 复杂平均延迟 3973ms→18310ms（P95 27818ms）、3.0 次工具调用、降级率 0% |
| 16:43 | `20261224_164307_AB-compare` | compare | — | 简单题等价；复杂题正确率/完成率/AR 显著提升、延迟约 4.6 倍（**决策：启用混合路由，保持 30s 预算并监控 timeout**）；B 组简单延迟受检索缓存影响不可比 |

## 演进脉络

```
v1 口径（80 题，doc 级 HitRate 主线）
P0 基线 0.2000（格式缺口天花板）
  └─ P1 格式感知分块 0.9250（chunk 500/50 + [section_path] 前缀）
       └─ P2 hybrid 1.0000（BM25 补召回）
            └─ P2 hybrid+rerank 1.0000 + MRR 双满分 ──→ 天花板效应
                                                      │
v2 口径（260 题难集，doc/passage 级 HitRate 主线）      │
EV2-legacy 0.5769/0.4269 ←────────────────────────────┘
  └─ dense-only 0.6885/0.5000
       └─ hybrid 0.7462/0.6269
            └─ hybrid+rerank 0.8038/0.7769（v2 最优检索配置 = 生产默认）
                 ├─ P3 multi_query 0.8154/0.7769（doc +3 题，但 passage MRR -0.0051、成本高，保持 off）
                 ├─ P3 hyde 0.7923/0.7269（明显下降，弃用）
                 ├─ P3b multi-query 0.8115/0.7731、multi-query-fuse 0.8077/0.7808（同配置两次运行差 1~2 题；fuse 无净收益，均不启用）
                 └─ P4 收尾验证 0.8038/0.7769 ≡ P3-off（MRR 尾数 0.0002；工程改造零回归，热更新重建等价）

生产链路定格：dense(20)+bm25(20) → RRF(20) → gte-rerank-v2 top5，query_optimize.mode=off，fuse_then_rerank=false
全程 Faithfulness 1.0000（零幻觉）
P4 起全部检索参数可经设置页热更新在线调整（不重启即时生效）

P5 混合架构（上层编排，检索链路不变；10 简单 + 10 复杂 A/B）
  ├─ 简单题：B ≡ A（doc/passage 80%/70% 一致，AR 0.90 一致，正确率 0.70/0.75 属裁判波动）
  └─ 复杂题：正确率 0.45→0.80、任务完成率 50%→90%、AR 0.82→0.97（延迟 4.0s→18.3s，P95 27.8s，降级 0%）
```

## 待办（后续评测）

- P0→P5 已全部收官；P5 为 10+10 小样本，单题裁判档位变化即可造成约 ±0.05~0.10 的均值波动，后续应扩量（复杂集全量 20 题、简单集分层抽样、多次重复取均值）验证收益稳定性，并重点跟踪 `timeout` 降级占比（P95 已到 27.8s，贴近 30s 预算）。
- 后续新增能力（多轮对话/引用溯源增强等）视项目推进按需追加 v2 口径评测与对比，并同步回填执行文档附录 A 与本目录两份报告。
