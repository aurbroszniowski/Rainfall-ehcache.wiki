# Ehcache 3

## Operations

operations are part of a Scenario, e.g.

```
Scenario.scenario("Test phase").exec(
  Ehcache3Operations.put(Long.class, String.class))
);
```

**Here is the list of operations:**

put(K, V)

get()

remove()

putAll()

getAll()

removeAll()

putIfAbsent()

replace()

replaceForKeyAndValue()

removeForKeyAndValue()

