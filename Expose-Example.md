Expose examples.

## expose json primitives

```java
    exposer.expose(1).withName("int");
    exposer.expose("hello").withName("string");
    exposer.expose(false).withName("bool");
    exposer.expose(3.0).withName("float");
```

will output json as

```json
{
 "int":1,
 "string":"hello",
 "bool":false,
 "float":3.0
}

```

## expose simple array with name

```java
    List<Integer> values1 = Arrays.asList(1,2,3,4);
    int[] values2 = new int[]{5,6,7};

    exposer.expose(values1).withName("values1");
    exposer.expose(values2).withName("values2");
```

will output json as

```json
{
 "values1": [1,2,3,4],
 "values2": [5,6,7]
}
```

## expose simple array without name

```java
    List<Integer> values1 = Arrays.asList(1,2,3,4);

    exposer.expose(values1);
```

will output json as

```json
 [1, 2, 3, 4]
```

## expose map with name

```java
    Map map = new HashMap();
    map.put("one", 1);
    map.put("two", 2);

    exposer.expose(map).withName("data");
```

will output json as

```json
{
  "data": {
     "one": 1,
     "two": 2
  }
}
```

## expose map without name

```java
    Map map = new HashMap();
    map.put("one", 1);
    map.put("two", 2);

    exposer.expose(map);
```

will output json as

```json
 {
    "one": 1,
    "two": 2
 }

```

## expose single entity with name

```java
    Account account = new Account();
    
    exposer.expose(account).withNameAndMapping("account", AccountMappingEntity.class);
```

will output json as

```json
 {
    "account": {
        "username": "xxx",
        "age":  xx
    }
 }

```

## expose single entity without name

```java
    Account account = new Account();
    
    exposer.expose(account).withMapping(AccountMappingEntity.class);
```

will output json as

```json
 {
    "username": "xxx",
    "age":  xx
 }

```

## expose iterable entities with name

```java
    List<Account> accounts = ...;  // or Account[] accounts = ...
    
    exposer.expose(accounts).withNameAndMapping("accounts", AccountMappingEntity.class);
```

will output json as

```json
 {
    "accounts": [
        {
            "username": "xxx",
            "age":  xx
        },
        {
            "username": "xxx",
            "age":  xx
        }
    ]
 }

```

## expose iterable entities without name

```java
    List<Account> accounts = ...;  // or Account[] accounts = ...
    
    exposer.expose(accounts).withMapping(AccountMappingEntity.class);
```

will output json as

```json
   [
        {
            "username": "xxx",
            "age":  xx
        },
        {
            "username": "xxx",
            "age":  xx
        }
    ]


```