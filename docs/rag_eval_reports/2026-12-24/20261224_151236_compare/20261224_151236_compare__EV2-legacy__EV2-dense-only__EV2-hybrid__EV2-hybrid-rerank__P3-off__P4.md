# RAG 评测多版本对比

- 对比对象：EV2-legacy vs EV2-dense-only vs EV2-hybrid vs EV2-hybrid-rerank vs P3-off vs P4
- 生成时间：2026-12-24T15:12:36

## 检索指标

| 指标 | EV2-legacy | EV2-dense-only | EV2-hybrid | EV2-hybrid-rerank | P3-off | P4 |
|---|---|---|---|---|---|---|
| 题目数 | 260 | 260 | 260 | 260 | 260 | 260 |
| 文档级 HitRate@K | 0.5769 | 0.6885 | 0.7462 | 0.8038 | 0.8038 | 0.8038 |
| 片段级 HitRate@K | 0.4269 | 0.5000 | 0.6269 | 0.7769 | 0.7769 | 0.7769 |
| 文档级 MRR | 0.4679 | 0.4937 | 0.5358 | 0.5724 | 0.5724 | 0.5726 |
| 片段级 MRR | 0.3224 | 0.3396 | 0.4492 | 0.5585 | 0.5585 | 0.5587 |
| 文档级 Precision@K | 0.3192 | 0.2869 | 0.2746 | 0.3092 | 0.3092 | 0.3092 |
| 片段级 Precision@K | 0.1436 | 0.1023 | 0.1300 | 0.1585 | 0.1585 | 0.1585 |
| 内容召回率（重叠率均值） | 0.4543 | 0.5341 | 0.6477 | 0.7791 | 0.7791 | 0.7791 |

## 各版本评测条件

| 版本 | 评测时间 | 模式 | 题数 | K | 聊天模型 | 嵌入模型 | chunk | 评测集MD5 |
|---|---|---|---|---|---|---|---|---|
| EV2-legacy | 2026-12-23T16:59:59 | retrieval | 260 | 3 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
| EV2-dense-only | 2026-12-23T17:04:37 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
| EV2-hybrid | 2026-12-23T17:09:27 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
| EV2-hybrid-rerank | 2026-12-23T17:38:50 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
| P3-off | 2026-12-24T09:04:18 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
| P4 | 2026-12-24T15:11:24 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
