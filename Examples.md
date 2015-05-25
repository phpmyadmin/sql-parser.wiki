## `DELETE` Statements

```
DELETE LOW_PRIORITY
FROM
  `test`.users
WHERE
  `id`<3 AND (username="Dan" or username="Paul")
```

```
Array
(
  [0] => Array
    (
      [options] => Array
        (
          [options] => Array
            (
              [1] => LOW_PRIORITY
            )
        )
      [from] => Array
        (
          [0] => Array
            (
              [table] => users
              [database] => test
            )
        )
      [where] => Array
        (
          [0] => Array
            (
              [condition] => `id`<3
            )
          [1] => Array
            (
              [operator] => AND
            )
          [2] => Array
            (
              [operator] => (
            )
          [3] => Array
            (
              [condition] => username="Dan"
            )
          [4] => Array
            (
              [operator] => OR
            )
          [5] => Array
            (
              [condition] => username="Paul"
            )
          [6] => Array
            (
              [operator] => )
            )
        )
    )
)
```

## `SELECT` Statements

```
SELECT ALL
  id,
  test.`users`.username AS `name`
FROM
  `test`.users
WHERE
  id > 0
ORDER BY
  username DESC,
  id ASC
LIMIT 3 OFFSET 2
```

```
Array
(
  [0] => Array
    (
      [options] => Array
        (
          [options] => Array
            (
              [1] => ALL
            )
        )
      [expr] => Array
        (
          [0] => Array
            (
              [column] => id
            )
          [1] => Array
            (
              [column] => username
              [table] => users
              [database] => test
              [alias] => name
            )
        )
      [from] => Array
        (
          [0] => Array
            (
              [table] => users
              [database] => test
            )
        )
      [where] => Array
        (
          [0] => Array
            (
              [condition] => id>0
            )
        )
      [order] => Array
        (
          [0] => Array
            (
              [type] => DESC
              [field] => username
            )
          [1] => Array
            (
              [type] => ASC
              [field] => id
            )
        )
      [limit] => Array
        (
          [offset] => 2
          [row_count] => 3
        )
    )
)
```

### `UPDATE` Statements

```
UPDATE
  users
SET
  username = "Dan"
WHERE
  username = "Paul"
LIMIT 1 OFFSET 2
```

```
Array
(
  [0] => Array
    (
      [from] => Array
        (
          [0] => Array
            (
              [table] => users
            )
        )
      [set] => Array
        (
          [0] => Array
            (
              [name] => username
              [value] => Dan
            )
        )
      [where] => Array
        (
          [0] => Array
            (
              [condition] => username="Paul"
            )
        )
      [limit] => Array
        (
          [offset] => 2
          [row_count] => 1
        )
    )
)
```

### `INSERT` Statements

```
INSERT LOW_PRIORITY
INTO
  users(`id`, `username`, `password`)
VALUES
  (1, "Dan", "5d41402abc4b2a76b9719d911017c592"),
  (2, "Paul", "7d793037a0760186574b0282f2f435e7")
```

```
Array
(
  [0] => Array
    (
      [options] => Array
        (
          [options] => Array
            (
              [1] => LOW_PRIORITY
            )
        )
      [into] => Array
        (
          [table] => users
          [fields] => Array
            (
              [0] => id
              [1] => username
              [2] => password
            )
        )
      [values] => Array
        (
          [0] => Array
            (
              [values] => Array
                (
                  [0] => 1
                  [1] => Dan
                  [2] => 5d41402abc4b2a76b9719d911017c592
                )
            )
          [1] => Array
            (
              [values] => Array
                (
                  [0] => 2
                  [1] => Paul
                  [2] => 7d793037a0760186574b0282f2f435e7
                )
            )
        )
    )
)
```