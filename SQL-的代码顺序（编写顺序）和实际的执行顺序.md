SQL 的代码顺序（编写顺序）和实际的执行顺序是不一样的。SQL 的执行是基于“逻辑查询处理顺序”，即查询执行的顺序是按数据库引擎解析 SQL 的方式来进行的。下面用一个综合的查询示例来说明这些 SQL 语法的代码顺序和执行顺序。

## SQL 查询代码顺序
SQL 查询代码通常按照以下顺序编写：

```sql
WITH cte_name AS ( -- 1. CTE (可选)
    SELECT ...
)
SELECT -- 2. SELECT
    columns
FROM -- 3. FROM
    table_name
JOIN -- 4. JOIN (可选)
    other_table ON conditions
WHERE -- 5. WHERE (可选)
    conditions
GROUP BY -- 6. GROUP BY (可选)
    columns
HAVING -- 7. HAVING (可选)
    aggregate_conditions
UNION / UNION ALL -- 8. UNION (可选)
    SELECT ...
ORDER BY -- 9. ORDER BY (可选)
    columns
LIMIT -- 10. LIMIT (可选)
    number;
```

## SQL 查询执行顺序
SQL 查询的实际执行顺序与编写顺序不同。通常，查询的执行顺序是这样的：

1. **FROM 子句**：首先处理 `FROM` 子句，确定要从哪个表或视图中获取数据。
   - **JOIN**：如果存在 `JOIN`，会在 `FROM` 阶段进行表的连接。
   
2. **WHERE 子句**：执行 `WHERE` 子句，对满足条件的行进行筛选。

3. **GROUP BY 子句**：如果有 `GROUP BY`，在 `WHERE` 过滤后的基础上，按指定的列对结果进行分组。

4. **HAVING 子句**：对分组后的结果集进行进一步的过滤，通常用来筛选聚合函数结果。

5. **SELECT 子句**：在数据筛选、分组之后，选择需要的列进行返回。

6. **DISTINCT**：去除 `SELECT` 结果中的重复行（如果有 `DISTINCT` 关键字）。

7. **UNION / UNION ALL**：如果有 `UNION`，则将两个结果集合并在一起。

8. **ORDER BY 子句**：对最终的结果进行排序。

9. **LIMIT 子句**：限制返回的行数。

10. **CTE 和子查询**：CTE（公共表表达式）和子查询在它们所依赖的查询阶段之前执行，比如 CTE 通常在 `FROM` 阶段处理，子查询在执行顺序中作为其嵌套查询的一部分。

## 示例

举个综合的例子：

```sql
WITH top_sales AS (
    SELECT salesperson_id, SUM(sales_amount) AS total_sales
    FROM sales
    GROUP BY salesperson_id
    HAVING SUM(sales_amount) > 10000
)
SELECT s.salesperson_name, t.total_sales
FROM salespeople s
JOIN top_sales t ON s.salesperson_id = t.salesperson_id
WHERE s.region = 'East'
ORDER BY t.total_sales DESC
LIMIT 10;
```

### 执行顺序：

1. **FROM sales**：首先从 `sales` 表中读取数据。
2. **GROUP BY salesperson_id**：对销售数据按销售人员 ID 进行分组。
3. **HAVING SUM(sales_amount) > 10000**：筛选出总销售额大于 10000 的销售人员。
4. **WITH CTE (top_sales)**：CTE 在 `FROM` 子句之前被解析和执行，并为后续查询提供数据。
5. **JOIN**：将 `salespeople` 表和 CTE 结果 `top_sales` 连接起来。
6. **WHERE s.region = 'East'**：筛选出地区为 "East" 的销售人员。
7. **SELECT**：选择需要的列进行输出。
8. **ORDER BY t.total_sales DESC**：按销售额降序排列。
9. **LIMIT 10**：限制返回的行数为 10 行。

通过这个例子，能直观地看到 SQL 的执行顺序和编写顺序的不同。

在 SQL 查询中，如果存在 **子查询（Subquery）**，它们的执行顺序会根据它们所嵌套的位置来决定。子查询通常可以出现在 `SELECT`、`FROM`、`WHERE` 等子句中，不同位置的子查询会在不同阶段被执行。

我们将通过一些例子来说明子查询的执行顺序，并结合执行顺序的完整流程来更好地理解。

### 1. **子查询在 `SELECT` 中**

子查询位于 `SELECT` 子句时，通常会在主查询的 `SELECT` 子句执行之前处理。其执行顺序是：先执行主查询的其他部分（如 `FROM`、`JOIN`、`WHERE` 等），然后在 `SELECT` 阶段计算子查询的值。

**示例：**

```sql
SELECT salesperson_id,
       (SELECT AVG(sales_amount) FROM sales WHERE sales.salesperson_id = s.salesperson_id) AS avg_sales
FROM salespeople s;
```

### 执行顺序：
1. **FROM salespeople s**：首先从 `salespeople` 表中读取数据。
2. **SELECT**：对于每一行 `salespeople` 中的销售人员 ID，执行子查询：
   - **子查询**：从 `sales` 表中查找与当前销售人员 ID 匹配的销售记录，计算平均销售额 `AVG(sales_amount)`。
   
主查询在 `SELECT` 阶段的每一行都执行子查询。

---

### 2. **子查询在 `FROM` 中**

当子查询出现在 `FROM` 子句中时，通常被称为“派生表”或“内联视图”。此时，子查询会先执行，并作为临时表供主查询使用。

**示例：**

```sql
SELECT t.salesperson_id, t.total_sales
FROM (
    SELECT salesperson_id, SUM(sales_amount) AS total_sales
    FROM sales
    GROUP BY salesperson_id
) t
WHERE t.total_sales > 10000;
```

### 执行顺序：
1. **子查询（FROM 内）**：
   - **FROM sales**：从 `sales` 表读取数据。
   - **GROUP BY salesperson_id**：对销售数据按销售人员 ID 进行分组。
   - **SUM(sales_amount)**：计算每个销售人员的总销售额。
2. **主查询的 FROM**：子查询的结果作为临时表 `t`，主查询使用这个表继续进行。
3. **WHERE t.total_sales > 10000**：筛选出总销售额大于 10000 的销售人员。
4. **SELECT**：选择需要的列进行返回。

---

### 3. **子查询在 `WHERE` 中**

当子查询出现在 `WHERE` 子句时，通常用于过滤数据。子查询会在主查询的 `WHERE` 条件之前执行，先生成子查询结果，然后主查询再根据子查询的结果过滤数据。

**示例：**

```sql
SELECT salesperson_id, salesperson_name
FROM salespeople s
WHERE s.salesperson_id IN (
    SELECT salesperson_id
    FROM sales
    WHERE sales_amount > 10000
);
```

### 执行顺序：
1. **子查询**：
   - **FROM sales**：从 `sales` 表中读取数据。
   - **WHERE sales_amount > 10000**：筛选出销售额大于 10000 的销售人员 ID。
2. **主查询的 WHERE**：根据子查询的结果，在 `salespeople` 表中找到相应的销售人员。
3. **SELECT**：选择匹配条件的销售人员 ID 和名字。

---

### 4. **子查询在 `HAVING` 中**

子查询出现在 `HAVING` 子句时，用于过滤分组后的结果，通常是与聚合函数一起使用。

**示例：**

```sql
SELECT salesperson_id, SUM(sales_amount) AS total_sales
FROM sales
GROUP BY salesperson_id
HAVING SUM(sales_amount) > (
    SELECT AVG(total_sales)
    FROM (
        SELECT SUM(sales_amount) AS total_sales
        FROM sales
        GROUP BY salesperson_id
    ) subquery
);
```

### 执行顺序：
1. **FROM sales**：从 `sales` 表读取数据。
2. **GROUP BY salesperson_id**：对销售数据按销售人员 ID 进行分组。
3. **SUM(sales_amount)**：计算每个销售人员的总销售额。
4. **HAVING**：在执行 `HAVING` 时，先执行子查询：
   - **子查询（FROM 内的子查询）**：从 `sales` 表中获取每个销售人员的总销售额，并计算这些总销售额的平均值。
   - **主查询的 HAVING**：与子查询结果进行比较，筛选出总销售额大于平均总销售额的销售人员。

---

### 综合执行顺序

完整 SQL 查询的执行顺序总结为：

1. **FROM**：处理表的选择和连接，包括子查询、CTE、JOIN 等。
2. **WHERE**：基于条件过滤行。
3. **GROUP BY**：对结果集进行分组。
4. **HAVING**：对分组后的结果进行过滤。
5. **SELECT**：选择要返回的列，处理子查询。
6. **DISTINCT**：去除重复行（如果有）。
7. **ORDER BY**：对结果集排序。
8. **LIMIT**：限制返回行数。
9. **UNION / UNION ALL**：如果有，合并多个结果集。

子查询根据其出现的位置，在相应的阶段执行。