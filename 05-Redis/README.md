# 05 Redis（资料清单）

> 目标：能把 Redis 讲成“场景题”：缓存/锁/延时任务/消息队列/限流，并能讲清原理与坑。

## 主线必读
- Redis 常见面试题（上/下）：
  - https://www.javaguide.cn/database/redis/redis-questions-01.html
  - https://www.javaguide.cn/database/redis/redis-questions-02.html

## 数据结构与底层
- 5 种基本数据类型：https://www.javaguide.cn/database/redis/redis-data-structures-01.html
- 3 种特殊数据类型：https://www.javaguide.cn/database/redis/redis-data-structures-02.html
- 跳表（Zset）：https://www.javaguide.cn/database/redis/redis-skiplist.html

## 关键机制（必会）
- 持久化：https://www.javaguide.cn/database/redis/redis-persistence.html
- 内存碎片：https://www.javaguide.cn/database/redis/redis-memory-fragmentation.html
- 常见阻塞原因：https://www.javaguide.cn/database/redis/redis-common-blocking-problems-summary.html

## 场景题（强烈建议至少选 2 个练口述）
- 缓存基础（穿透/击穿/雪崩）：https://www.javaguide.cn/database/redis/cache-basics.html
- 延时任务：https://www.javaguide.cn/database/redis/redis-delayed-task.html
- Redis 做消息队列（Streams）：https://www.javaguide.cn/database/redis/redis-stream-mq.html

## 本文件夹建议产出
- `Redis题目卡.md`
- `缓存三连（穿透/击穿/雪崩）-口述稿.md`
- `Redis分布式锁-口述稿.md`

## 本地打卡文件（先做这个）
- [高频题清单](高频题清单.md)
- [高频题详解](高频题详解.md)
- [口述稿大纲](口述稿大纲.md)
- [实战排查清单](实战排查清单.md)
