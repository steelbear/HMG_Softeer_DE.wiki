# `Count(Distinct Countries)`와 `Count(*)`의 차이
- `Count(Distinct Countries)`
    - 집계시 NULL 제외
- `Count(*)`
    - NULL 상관 없이 row 수로 집계

# `LIMIT`
- MySQL와 동일하게 `LIMIT` 사용

# `ANY`와 `ALL`
- `ANY`와 `ALL` 모두 지원하지 않지만 대체 가능
  - `ANY`는 `IN`으로 변경 가능
```SQL
SELECT ProductName FROM Products
WHERE ProductID IN (SELECT ProductID
                    FROM [Order Details]
                    WHERE Quantity =1 0);
```
  - `ALL`은 몇가지 방법으로 대체 가능
    - 결국 결과가 동일한 쿼리로 변환 (MAX, MIN)
    - `COUNT` 함수를 이용한 방법
```SQL
SELECT ProductName, ProductID
FROM Products P
WHERE 
(SELECT COUNT(ProductID) FROM [Order Details] O WHERE O.Quantity = 10)
    = (SELECT COUNT(ProductID) FROM [Order Details] O WHERE O.Quantity = 10 AND O.ProductID <= P.ProductID);
```

# `SELECT INTO`
- `CREATE TABLE ... AS`로 대체 가능
```SQL
CREATE TABLE CustomersBackup2017 AS SELECT * FROM Customers;
```
- 외부 데이터베이스는 `ATTACH DATABASE`로 불러올 수 있다
```SQL
ATTACH DATABASE 'northwind_bak.db' AS external_db;
CREATE TABLE ProductsBackup AS SELECT * FROM external_db.Products;
DETACH DATABASE external_db;
```

# Stored Procedure
- SQLite에게는 필요없는 기능
  - 다른 데이터베이스는 여러 클라이언트에게 쿼리를 받기 때문에 한 클라이언트가 여러 줄의 쿼리를 실행하면 원자성(Atomic)을 보장할 수 없음
  - 하지만 SQLite의 클라이언트는 대체로 통합된 애플리케이션 자체이므로 궅이 Procedure를 선언하지 않고 `cur.executescript`를 실행