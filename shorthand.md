Jine offers shorthand for automatically creating single-use database connections and transactions. This is best explained by example. All of the following snippets of code are the same:

```ts
await jine.$my_store.$my_index.add(item);
```
automatically creates a database connection and transaction, and is the same as
```ts
await jine.connect(async connection => {
  await connection.$my_store.$my_index.add(item);
});
```
which automatically creates a transaction, and is the same as
```ts
await jine.connect(async connection => {
  await connection.transact(async transaction => {
    await transaction.$my_store.$my_index.add(item);
  });
});
```
which is the same as
```ts
await jine.connect(async connection => {
  await connection.transact(async transaction => {
    const store = transaction.stores['my_store'];
    await store.$my_index.add(item);
  });
});
```
which is the same as
```ts
await jine.connect(async connection => {
  await connection.transact(async transaction => {
    const store = transaction.stores['my_store'];
    const index = store.indexes['my_index'];
    await index.add(item);
  });
});
```