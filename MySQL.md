## 慢查询分析

* 用mysqldumpslow查询最慢的几条查询`mysqldumpslow -t 30 mysql-slow-queries.log`
* `show global status like '%slow%'`查看慢查询数
* `explain`分析查询计划