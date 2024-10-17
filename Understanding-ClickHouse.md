# Topics
* Good explanation how MergeTree store and access data
> * [Адаптивная гранулярность индекса в MergeTree таблицах](https://www.youtube.com/watch?v=7pyNmackUTw)
* Query Execution Pipeline explanation
> * https://www.youtube.com/watch?v=n-C-6HYqB7Q
> * https://www.youtube.com/watch?v=s127bDn-pD4
> * EXPLAIN - https://youtu.be/ckChUkC3Pns?t=1347
* Performance analyze
> * [HighLoad: Анализ производительности запросов в ClickHouse](https://www.youtube.com/watch?v=ondHe_JUyW4)
> * [Tools to analyse slow queries in ClickHouse](https://engineering.contentsquare.com/2022/tools-to-analyse-slow-query-clickhouse/)
* MergeTree projections
> * https://www.tinybird.co/blog-posts/projections
> * https://clickhouse.com/docs/en/guides/improving-query-performance/sparse-primary-indexes/sparse-primary-indexes-multiple/#option-3-projections
> * https://medium.com/datadenys/using-projections-to-speedup-queries-in-clickhouse-cd58e393b1cd
* Compression
> * How to speed up LZ4 decompression in ClickHouse? - https://habr.com/ru/company/yandex/blog/457612/
* String optimizations
> * [Оптимизация строк в ClickHouse. Доклад Яндекса](https://habr.com/ru/company/yandex/blog/492868/)
> * https://presentations.clickhouse.com/meetup19/string_optimization.pdf
* Memory optimizations
> * https://prog.world/how-clickhouse-removes-its-own-code-from-memory-and-switches-to-using-huge-pages/
* JIT-компиляция запросов в ClickHouse
> * https://maksimkita.com/blog/jit_in_clickhouse.html
> * https://www.youtube.com/watch?v=NAm90O8Bmr8
* Introspection
> * track allocations with flamegraph - https://github.com/ClickHouse/ClickHouse/pull/38953
> * https://clickhouse.com/blog/monitoring-troubleshooting-select-queries-clickhouse
> * https://clickhouse.com/blog/clickhouse-debugging-issues-with-system-tables
> * https://www.youtube.com/watch?v=hP6G2Nlz_cA

* Materialized Views
> * https://double.cloud/blog/posts/2022/12/performance-impact-of-materialized-views-in-clickhouse
* Hash tables
> * [Как устроены хэш-таблицы в ClickHouse](https://www.youtube.com/watch?v=EoX82TEz2sQ)
> * [Zero cost-абстракции на примере хэш-таблиц в ClickHouse](https://www.youtube.com/watch?v=qcKwkmzwM_E)
* GROUP BY
> * [Параллельный и распределённый GROUP BY](https://www.youtube.com/watch?v=SrucFOs8Y6c)
* Parallel replicas
> * https://www.tinybird.co/blog-posts/adding-join-support-for-parallel-replicas-on-clickhouse
* inserts / loading data
> https://clickhouse.com/blog/supercharge-your-clickhouse-data-loads-part2

# Performance topics
* Vectorization
> * https://cvw.cac.cornell.edu/vector/default

# Details
* Dynamic pipeline
> https://github.com/ClickHouse/ClickHouse/blob/7d6d0676ce70a246796e15a6328941514e9eed45/src/Processors/Executors/ExecutingGraph.cpp#L215
> https://github.com/ClickHouse/ClickHouse/blob/7d6d0676ce70a246796e15a6328941514e9eed45/src/Processors/Transforms/MergeSortingTransform.cpp#L224-L225
> https://github.com/ClickHouse/ClickHouse/blob/7d6d0676ce70a246796e15a6328941514e9eed45/src/Processors/Transforms/SortingTransform.cpp#L229-L230
> https://github.com/ClickHouse/ClickHouse/blob/7d6d0676ce70a246796e15a6328941514e9eed45/src/Processors/Transforms/MergeSortingTransform.cpp#L98

# Crash analysis
* good example
> https://github.com/ClickHouse/ClickHouse/pull/49673#issuecomment-1539201910

