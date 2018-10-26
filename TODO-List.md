## 发现的bugs
1. 多个nodes的情况下，调用table.Get不能收到返回 [done]


## 待完成的feature
1. app_blocker 应该给每个app_thread_id 下的每个 model_id 分配一个callback, 目前只给app_thread_id分配了callback。（app_blocker.hpp:59）
2. 容错性
3. 一致性哈希
4. vector storage
5. server side支持更多操作(目前只支持Add)：Assign, UDF