Some parts of the parse trees have been removed to keep this page short. If you want to regenerate parse trees for the queries below, you can find the script that does that [here](https://github.com/udan11/sql-parser-test).

## `CREATE TABLE` Statements

```
CREATE TABLE IF NOT EXISTS users (
	`id` INT NOT NULL AUTO_INCREMENT,
	username VARCHAR(64) NULL,
	`password` VARCHAR(256) DEFAULT '123456',
	CONSTRAINT pk_id PRIMARY KEY (`id`)
) ENGINE=InnoDB
```

```
Array
(
    [0] => SqlParser\Statements\CreateStatement Object
        (
            [name] => SqlParser\Components\Expression Object
                (
                    [database] => 
                    [table] => users
                    [column] => 
                    [expr] => users
                    [alias] => 
                    [function] => 
                    [subquery] => 
                )

            [entityOptions] => SqlParser\Components\OptionsArray Object
                (
                    [options] => Array
                        (
                            [1] => Array
                                (
                                    [name] => ENGINE
                                    [equals] => 1
                                    [expr] => InnoDB
                                    [value] => InnoDB
                                )

                        )

                )

            [fields] => Array
                (
                    [0] => SqlParser\Components\CreateDefinition Object
                        (
                            [name] => id
                            [isConstraint] => 
                            [type] => SqlParser\Components\DataType Object
                                (
                                    [name] => INT
                                    [parameters] => Array
                                        (
                                        )

                                    [options] => SqlParser\Components\OptionsArray Object
                                        (
                                            [options] => Array
                                                (
                                                )

                                        )

                                )

                            [key] => 
                            [references] => 
                            [options] => SqlParser\Components\OptionsArray Object
                                (
                                    [options] => Array
                                        (
                                            [1] => NOT NULL
                                            [3] => AUTO_INCREMENT
                                        )

                                )

                        )

                    [1] => SqlParser\Components\CreateDefinition Object
                        (
                            [name] => username
                            [isConstraint] => 
                            [type] => SqlParser\Components\DataType Object
                                (
                                    [name] => VARCHAR
                                    [parameters] => Array
                                        (
                                            [0] => 64
                                        )

                                    [options] => SqlParser\Components\OptionsArray Object
                                        (
                                            [options] => Array
                                                (
                                                )

                                        )

                                )

                            [key] => 
                            [references] => 
                            [options] => SqlParser\Components\OptionsArray Object
                                (
                                    [options] => Array
                                        (
                                            [1] => NULL
                                        )

                                )

                        )

                    [2] => SqlParser\Components\CreateDefinition Object
                        (
                            [name] => password
                            [isConstraint] => 
                            [type] => SqlParser\Components\DataType Object
                                (
                                    [name] => VARCHAR
                                    [parameters] => Array
                                        (
                                            [0] => 256
                                        )

                                    [options] => SqlParser\Components\OptionsArray Object
                                        (
                                            [options] => Array
                                                (
                                                )

                                        )

                                )

                            [key] => 
                            [references] => 
                            [options] => SqlParser\Components\OptionsArray Object
                                (
                                    [options] => Array
                                        (
                                            [2] => Array
                                                (
                                                    [name] => DEFAULT
                                                    [equals] => 
                                                    [expr] => '123456'
                                                    [value] => 123456
                                                )

                                        )

                                )

                        )

                    [3] => SqlParser\Components\CreateDefinition Object
                        (
                            [name] => pk_id
                            [isConstraint] => 1
                            [type] => 
                            [key] => SqlParser\Components\Key Object
                                (
                                    [name] => 
                                    [columns] => Array
                                        (
                                            [0] => id
                                        )

                                    [type] => PRIMARY KEY
                                    [options] => SqlParser\Components\OptionsArray Object
                                        (
                                            [options] => Array
                                                (
                                                )

                                        )

                                )

                            [references] => 
                            [options] => 
                        )

                )

            [table] => 
            [return] => 
            [parameters] => 
            [body] => Array
                (
                )

            [options] => SqlParser\Components\OptionsArray Object
                (
                    [options] => Array
                        (
                            [6] => TABLE
                            [7] => IF NOT EXISTS
                        )

                )

            [first] => 0
            [last] => 55
        )

)
```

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
    [0] => SqlParser\Statements\DeleteStatement Object
        (
            [from] => Array
                (
                    [0] => SqlParser\Components\Expression Object
                        (
                            [database] => test
                            [table] => users
                            [column] => 
                            [expr] => `test`.users
                            [alias] => 
                            [function] => 
                            [subquery] => 
                        )

                )

            [partition] => 
            [where] => Array
                (
                    [0] => SqlParser\Components\Condition Object
                        (
                            [identifiers] => Array
                                (
                                    [0] => id
                                )

                            [isOperator] => 
                            [expr] => `id`<3
                        )

                    [1] => SqlParser\Components\Condition Object
                        (
                            [identifiers] => Array
                                (
                                )

                            [isOperator] => 1
                            [expr] => AND
                        )

                    [2] => SqlParser\Components\Condition Object
                        (
                            [identifiers] => Array
                                (
                                    [0] => username
                                    [1] => Dan
                                )

                            [isOperator] => 
                            [expr] => (username="Dan"
                        )

                    [3] => SqlParser\Components\Condition Object
                        (
                            [identifiers] => Array
                                (
                                )

                            [isOperator] => 1
                            [expr] => OR
                        )

                    [4] => SqlParser\Components\Condition Object
                        (
                            [identifiers] => Array
                                (
                                    [0] => username
                                    [1] => Paul
                                )

                            [isOperator] => 
                            [expr] => username="Paul")
                        )

                )

            [order] => 
            [limit] => 
            [options] => SqlParser\Components\OptionsArray Object
                (
                    [options] => Array
                        (
                            [1] => LOW_PRIORITY
                        )

                )

            [first] => 0
            [last] => 28
        )

)
```

## `SELECT` Statements

```
SELECT ALL MAX_STATEMENT_TIME = 10
	id,
	test.`users`.username AS `name`
FROM
	`test`.users
	PARTITION (p1, p2)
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
    [0] => SqlParser\Statements\SelectStatement Object
        (
            [expr] => Array
                (
                    [0] => SqlParser\Components\Expression Object
                        (
                            [database] => 
                            [table] => 
                            [column] => id
                            [expr] => id
                            [alias] => 
                            [function] => 
                            [subquery] => 
                        )

                    [1] => SqlParser\Components\Expression Object
                        (
                            [database] => test
                            [table] => users
                            [column] => username
                            [expr] => test.`users`.username
                            [alias] => name
                            [function] => 
                            [subquery] => 
                        )

                )

            [from] => Array
                (
                    [0] => SqlParser\Components\Expression Object
                        (
                            [database] => test
                            [table] => users
                            [column] => 
                            [expr] => `test`.users
                            [alias] => 
                            [function] => 
                            [subquery] => 
                        )

                )

            [partition] => SqlParser\Components\ArrayObj Object
                (
                    [raw] => Array
                        (
                            [0] => p1
                            [1] => p2
                        )

                    [values] => Array
                        (
                            [0] => p1
                            [1] => p2
                        )

                )

            [where] => Array
                (
                    [0] => SqlParser\Components\Condition Object
                        (
                            [identifiers] => Array
                                (
                                    [0] => id
                                )

                            [isOperator] => 
                            [expr] => id > 0
                        )

                )

            [group] => 
            [having] => 
            [order] => Array
                (
                    [0] => SqlParser\Components\OrderKeyword Object
                        (
                            [expr] => SqlParser\Components\Expression Object
                                (
                                    [database] => 
                                    [table] => 
                                    [column] => username
                                    [expr] => username
                                    [alias] => 
                                    [function] => 
                                    [subquery] => 
                                )

                            [type] => DESC
                        )

                    [1] => SqlParser\Components\OrderKeyword Object
                        (
                            [expr] => SqlParser\Components\Expression Object
                                (
                                    [database] => 
                                    [table] => 
                                    [column] => id
                                    [expr] => id
                                    [alias] => 
                                    [function] => 
                                    [subquery] => 
                                )

                            [type] => ASC
                        )

                )

            [limit] => SqlParser\Components\Limit Object
                (
                    [offset] => 2
                    [rowCount] => 3
                )

            [procedure] => 
            [into] => 
            [join] => 
            [union] => Array
                (
                )

            [options] => SqlParser\Components\OptionsArray Object
                (
                    [options] => Array
                        (
                            [1] => ALL
                            [3] => Array
                                (
                                    [name] => MAX_STATEMENT_TIME
                                    [equals] => 1
                                    [expr] => 10
                                    [value] => 10
                                )

                        )

                )

            [first] => 0
            [last] => 63
        )

)
```

## `UPDATE` Statements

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
    [0] => SqlParser\Statements\UpdateStatement Object
        (
            [tables] => Array
                (
                    [0] => SqlParser\Components\Expression Object
                        (
                            [database] => 
                            [table] => users
                            [column] => 
                            [expr] => users
                            [alias] => 
                            [function] => 
                            [subquery] => 
                        )

                )

            [set] => Array
                (
                    [0] => SqlParser\Components\SetOperation Object
                        (
                            [column] => username
                            [value] => "Dan"
                        )

                )

            [where] => Array
                (
                    [0] => SqlParser\Components\Condition Object
                        (
                            [identifiers] => Array
                                (
                                    [0] => username
                                    [1] => Paul
                                )

                            [isOperator] => 
                            [expr] => username = "Paul"
                        )

                )

            [order] => 
            [limit] => SqlParser\Components\Limit Object
                (
                    [offset] => 2
                    [rowCount] => 1
                )

            [options] => SqlParser\Components\OptionsArray Object
                (
                    [options] => Array
                        (
                        )

                )

            [first] => 0
            [last] => 26
        )

)
```

## `INSERT` Statements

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
    [0] => SqlParser\Statements\InsertStatement Object
        (
            [into] => SqlParser\Components\IntoKeyword Object
                (
                    [type] => 
                    [dest] => SqlParser\Components\Expression Object
                        (
                            [database] => 
                            [table] => users
                            [column] => 
                            [expr] => users
                            [alias] => 
                            [function] => 
                            [subquery] => 
                        )

                    [columns] => Array
                        (
                            [0] => id
                            [1] => username
                            [2] => password
                        )

                )

            [values] => Array
                (
                    [0] => SqlParser\Components\ArrayObj Object
                        (
                            [raw] => Array
                                (
                                    [0] => 1
                                    [1] => "Dan"
                                    [2] => "5d41402abc4b2a76b9719d911017c592"
                                )

                            [values] => Array
                                (
                                    [0] => 1
                                    [1] => Dan
                                    [2] => 5d41402abc4b2a76b9719d911017c592
                                )

                        )

                    [1] => SqlParser\Components\ArrayObj Object
                        (
                            [raw] => Array
                                (
                                    [0] => 2
                                    [1] => "Paul"
                                    [2] => "7d793037a0760186574b0282f2f435e7"
                                )

                            [values] => Array
                                (
                                    [0] => 2
                                    [1] => Paul
                                    [2] => 7d793037a0760186574b0282f2f435e7
                                )

                        )

                )

            [options] => SqlParser\Components\OptionsArray Object
                (
                    [options] => Array
                        (
                            [1] => LOW_PRIORITY
                        )

                )

            [first] => 0
            [last] => 38
        )

)
```
