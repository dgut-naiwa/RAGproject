# RAG 评测多版本对比

- 对比对象：P3-off vs P3-multi-query vs P3-hyde
- 生成时间：2026-12-24T10:13:26

## 检索指标

| 指标 | P3-off | P3-multi-query | P3-hyde |
|---|---|---|---|
| 题目数 | 260 | 260 | 260 |
| 文档级 HitRate@K | 0.8038 | 0.8154 | 0.7923 |
| 片段级 HitRate@K | 0.7769 | 0.7769 | 0.7269 |
| 文档级 MRR | 0.5724 | 0.5734 | 0.5569 |
| 片段级 MRR | 0.5585 | 0.5534 | 0.5295 |
| 文档级 Precision@K | 0.3092 | 0.3000 | 0.3285 |
| 片段级 Precision@K | 0.1585 | 0.1592 | 0.1500 |
| 内容召回率（重叠率均值） | 0.7791 | 0.7818 | 0.7382 |

## 各版本评测条件

| 版本 | 评测时间 | 模式 | 题数 | K | 聊天模型 | 嵌入模型 | chunk | 评测集MD5 |
|---|---|---|---|---|---|---|---|---|
| P3-off | 2026-12-24T09:04:18 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
| P3-multi-query | 2026-12-24T09:45:01 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
| P3-hyde | 2026-12-24T10:12:53 | retrieval | 260 | 5 | deepseek-flash | text-embedding-v4 | 500/50 | a6236d6e |
