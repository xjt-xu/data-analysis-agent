# 数据表说明

## orders

### 字段说明
- order_id：订单 ID
- user_id：用户 ID
- amount：订单金额（人民币）
- order_date：下单日期，格式 YYYY-MM-DD
- city：下单城市

### 业务说明
- 一条记录表示一笔成功订单
- amount 已为最终成交金额

### 可回答的问题示例
- 2023 年北京的订单总金额是多少？
- 各城市订单金额对比
- 北京订单金额的时间趋势

### 示例 SQL
```sql
SELECT SUM(amount) AS total_amount
FROM orders
WHERE city = '北京';


> ✅ **注意**  
> - 每张表都写字段说明  
> - 写业务说明  
> - 写可回答问题示例  
> - 写示例 SQL → 这是 RAG 的核心  

---

# 二、README.md（Step 5）应该写在哪里

## 文件位置

