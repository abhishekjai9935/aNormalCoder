## 9 Dec, 2026
MongoDB sparse Indexing: Sparse indexing means MongoDB indexes only those documents where the indexed field exists

```
db.users.createIndex(
  { email: 1 },
  { sparse: true }
)
```

```
Sparse indexing excludes missing fields, not fields containing null.
```

<img width="660" height="233" alt="image" src="https://github.com/user-attachments/assets/b391d404-19e3-48ae-8167-3778c8204f95" />
