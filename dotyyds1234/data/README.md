# 憨巴龙王（@dotyyds1234）开源数据目录说明

> 本目录收录 **1,270** 条去重后的本人推文（精选 S/A 干货 **386** 条），按 **6 大板块 · 22 个小节** 互斥归档。

## 主表文件
- [`dotyyds1234_tweets.json`](dotyyds1234_tweets.json) / [`.csv`](dotyyds1234_tweets.csv)：分类推文（1,270 条；`tweetKind` 区分 original / reply / quote）
- [`dotyyds1234_featured.json`](dotyyds1234_featured.json) / [`.csv`](dotyyds1234_featured.csv)：S/A 级精选干货（386 条）
- [`dotyyds1234_mental_models.json`](dotyyds1234_mental_models.json) / [`.csv`](dotyyds1234_mental_models.csv)：核心心智模型（16 条，`quote` 均为原推逐字子串）
- [`ai_rag_index.json`](ai_rag_index.json)：本地全量 RAG 检索索引
- [`domains/`](domains/)：分板块切片

## 字段说明
- `favoriteCount` / `retweetCount` / `replyCount`：只有来自 zhulin025 存档的约 800 条有互动数据，其余为 0（表示缺数据，不代表无互动）；`viewCount` 全部缺失。
- `qualityTier`：S=可直接当教材的方法论/机制解释；A=具体可复用信息；B=零散信息；C=弱信息但保留。
