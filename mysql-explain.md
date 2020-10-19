mysql explain

使用explain可以分析查询语句的执行计划，下面是一个简单的实例。
mysql> explain select * from servers;
+----+-------------+---------+------+---------------+------+---------+------+------+-------+
| id | select_type | table   | type | possible_keys | key  | key_len | ref  | rows | Extra |
+----+-------------+---------+------+---------------+------+---------+------+------+-------+
|  1 | SIMPLE      | servers | ALL  | NULL          | NULL | NULL    | NULL |    1 | NULL  |
+----+-------------+---------+------+---------------+------+---------+------+------+-------+
1 row in set (0.03 sec)

一共有10个字段：
1. id：表示执行顺序，如果id相同，执行顺序从上到下；如果是子查询id会递增，id越大越先执行。
2. select_type: select查询的类型
     * SIMPLE: 简单select，不使用union或者子查询
     * PRIMARY: 查询中若包含任何复杂的子部分，最外层的select被标记为PRIMARY
     * UNION: UNION中的第二个或者后面的select语句
     * DEPENDENT UNION: UNION中的第二个或者后面的select语句,取决于外层的查询
     * UNION RESULT: UNION的结果
     * SUBQUERY: 子查询中的第一个select
     * DEPENDENT SUBQUERY:  子查询中的第一个select,取决于外层的查询
     * DERIVED: 派生表的select，from子句的子查询
     * UNCACHEABLE SUBQUERY: 一个子查询的结果不能被缓存，必须重新评估外链接的第一行
3. table: 使用的表
4. type: 表示mysql在表中找到所需行的方式
     * all: full table scan, mysql将遍历全表以找到匹配的行
     * index: full index scan, index值遍历索引树
     * range: 只检索给定范围的行，使用一个索引来选择行
     * ref: 表示上述表的连接匹配条件，即哪些列或常量被用来查询索引列上的值
     * eq_ref: 类似ref,区别就在使用的索引是唯一索引
     * const、system: 当mysql对查询某部分进行优化，并转化为一个常量时，使用这些类型访问。
     * null: 执行时甚至不用访问表或者索引。
5. possible_keys: 指出mysql能使用哪个索引在表中找到记录，查询涉及到的字段若存在索引，则索引将被列出来，但不一定被查询使用
6. key: mysql实际决定使用的键（索引）
7. key_len: 表示索引中使用的字节数
8. ref: 表的连接匹配条件
9. rows: 估算的找到所需记录所需要的读取的行数
10. extra:解决查询的详细信息
     *  