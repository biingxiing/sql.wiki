mysql Innodb 锁类型
  * 共享锁 行锁 读锁
  * 排他锁 行锁 写锁
  * 意向共享锁 读锁 表锁
  * 意向排他锁 写锁 表锁
  * 自增锁 

mvcc multi-version concurrency control 多版本并发控制。 
每个连接到数据库的客户端，在某个瞬间看到的是数据库的一个快照。写操作造成的变化在写操作完成之前对于其他客户端是不可见的。
当一个mvcc数据库需要更新一个数据记录时，它不会直接用新数据覆盖旧数据，而是将旧数据标记为过期并在别处增加新版本的数据。其他读操作都读之前存在的数据。

mvcc逻辑流程
1. 插入
 mysql表在创建时，每个表会有三列隐藏记录，其中和mvcc有关系的有两列： 数据行的版本号（DB_TRX_ID）和 删除版本号（DB_ROLL_PT）
插入数据时，DB_TRX_ID为当前事务id， DB_ROLL_PT为null
2. 删除
 删除数据时，将DB_ROLL_PT修改为当前事务id
3. 修改
 会先复制一条当前记录行数，当时修改新数据的DB_TRX_ID为当前事务id；把原来行的DB_ROLL_PT标记为当前事务id
4. 查询
 查找的DB_TRX_ID要早于当前版本号， DB_ROLL_PT要么为null，要么大于当前版本。

mvcc解决了 REPEATABLE READ和 READ COMMITTED 事务的并发问题