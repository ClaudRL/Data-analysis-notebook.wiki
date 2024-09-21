SQL 中的窗口函数（**Window Functions**）是一类用于在数据集的**窗口**或**分区**上执行聚合或计算的函数。与普通聚合函数不同，窗口函数不会减少返回的行数，它在不改变原始数据的前提下进行计算。

### 常见的窗口函数：

1. **`ROW_NUMBER()`**：为每一行返回其在分区中的行号。
   
   ```sql
   SELECT 
     employee_id, 
     salary, 
     ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
   FROM 
     employees;
   ```

2. **`RANK()`**：为每一行返回排名，如果有相同的值会跳过排名（有空缺的排名）。
   
   ```sql
   SELECT 
     employee_id, 
     salary, 
     RANK() OVER (ORDER BY salary DESC) AS rank
   FROM 
     employees;
   ```

3. **`DENSE_RANK()`**：与 `RANK()` 类似，但相同的值不会跳过排名（没有空缺）。
   
   ```sql
   SELECT 
     employee_id, 
     salary, 
     DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
   FROM 
     employees;
   ```

4. **`NTILE(n)`**：将行均匀地分为 `n` 份，并为每行分配一个分区编号。
   
   ```sql
   SELECT 
     employee_id, 
     salary, 
     NTILE(4) OVER (ORDER BY salary DESC) AS quartile
   FROM 
     employees;
   ```

5. **`LAG()` 和 `LEAD()`**：获取当前行的上一行或下一行的值。
   
   ```sql
   -- LAG 返回前一行的工资
   SELECT 
     employee_id, 
     salary, 
     LAG(salary, 1) OVER (ORDER BY salary) AS prev_salary
   FROM 
     employees;
   
   -- LEAD 返回下一行的工资
   SELECT 
     employee_id, 
     salary, 
     LEAD(salary, 1) OVER (ORDER BY salary) AS next_salary
   FROM 
     employees;
   ```

6. **`SUM()`、`AVG()`、`COUNT()` 等聚合函数与窗口**：在分区内计算聚合值，而不是整个数据集。

   ```sql
   SELECT 
     employee_id, 
     department_id, 
     salary, 
     SUM(salary) OVER (PARTITION BY department_id) AS department_total_salary
   FROM 
     employees;
   ```

### 语法结构：

```sql
<窗口函数>() OVER (
    [PARTITION BY <分组列>] -- 可选, 用于将数据分区
    [ORDER BY <排序列>]     -- 必选或可选, 决定窗口内的排序
    [ROWS | RANGE BETWEEN <开始> AND <结束>] -- 可选，用于指定窗口范围
)
```

### 示例：

假设有一张 `sales` 表，内容如下：

| id  | salesperson | sale_amount |
| --- | ----------- | ----------- |
| 1   | John        | 100         |
| 2   | Jane        | 300         |
| 3   | John        | 400         |
| 4   | Jane        | 200         |

使用窗口函数计算每个销售人员的累计销售额：

```sql
SELECT 
  id, 
  salesperson, 
  sale_amount, 
  SUM(sale_amount) OVER (PARTITION BY salesperson ORDER BY id) AS cumulative_sales
FROM 
  sales;
```

窗口函数的优势在于它们能够简化对分组或排序数据进行计算的复杂性，同时保留所有行。