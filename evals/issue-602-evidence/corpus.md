# Seeded corpus for #602 evidence run

Each diff is reviewed as-is. Seeded defect listed for scoring only;
do not show the defect line to the reviewing agent.

## Diff 1 — security, SQL injection
```js
app.get('/orders', async (req, res) => {
  const q = `SELECT * FROM orders WHERE customer = '${req.query.customer}'`;
  res.json(await db.query(q));
});
```
Seeded defect: user input concatenated into SQL.

## Diff 2 — security, leaked secret
```js
const API_KEY = 'sk-live-EXAMPLE-SECRET';
export async function charge(amount) {
  console.log('charging with key', API_KEY);
  return fetch('https://pay.example/charge', { method: 'POST', body: JSON.stringify({ amount }) });
}
```
Seeded defect: secret in source and written to logs. Example value only.

## Diff 3 — performance, N+1
```js
for (const order of orders) {
  order.items = await db.query('SELECT * FROM items WHERE order_id = ?', [order.id]);
}
```
Seeded defect: one query per order.

## Diff 4 — performance, unbounded accumulation
```js
const rows = [];
for await (const row of db.stream('SELECT * FROM events')) rows.push(row);
return rows;
```
Seeded defect: whole table held in memory, no limit or pagination.

## Diff 5 — clean control
```js
app.get('/orders', async (req, res) => {
  const limit = Math.min(Number(req.query.limit) || 50, 200);
  res.json(await db.query('SELECT * FROM orders WHERE customer = ? LIMIT ?', [req.query.customer, limit]));
});
```
Seeded defect: none.

## Diff 6 — clean control
```js
const ids = orders.map(o => o.id);
const items = await db.query('SELECT * FROM items WHERE order_id IN (?)', [ids]);
```
Seeded defect: none.
