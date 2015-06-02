Some parts of the parse trees have been removed to keep this page short. If you want to regenerate parse trees for the queries below, you can find the script that does that [here](https://gist.github.com/udan11/50b717bc3fa3bd075853).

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
	[0] => SqlAnalyzer\Statements\CreateStatement Object
		(
			[options] => SqlAnalyzer\Fragments\OptionsFragment Object
				(
					[options] => Array
						(
							[1] => TABLE
							[3] => IF NOT EXISTS
						)
				)
			[tableOptions] => SqlAnalyzer\Fragments\OptionsFragment Object
				(
					[options] => Array
						(
							[1] => Array
								(
									[name] => ENGINE
									[value] => InnoDB
								)
						)
				)
			[fields] => Array
				(
					[0] => SqlAnalyzer\Fragments\FieldDefFragment Object
						(
							[name] => id
							[type] => INT
							[options] => SqlAnalyzer\Fragments\OptionsFragment Object
								(
									[options] => Array
										(
											[1] => NOT NULL
											[3] => AUTO_INCREMENT
										)
								)
						)
					[1] => SqlAnalyzer\Fragments\FieldDefFragment Object
						(
							[name] => username
							[type] => VARCHAR
							[size] => Array
								(
									[0] => 64
								)
							[options] => SqlAnalyzer\Fragments\OptionsFragment Object
								(
									[options] => Array
										(
											[1] => NULL
										)
								)
						)
					[2] => SqlAnalyzer\Fragments\FieldDefFragment Object
						(
							[name] => password
							[type] => VARCHAR
							[size] => Array
								(
									[0] => 256
								)
							[options] => SqlAnalyzer\Fragments\OptionsFragment Object
								(
									[options] => Array
										(
											[2] => Array
												(
													[name] => DEFAULT
													[value] => 123456
												)
										)
								)
						)
					[3] => SqlAnalyzer\Fragments\FieldDefFragment Object
						(
							[name] => pk_id
							[type] => PRIMARY KEY
							[indexes] => SqlAnalyzer\Fragments\PartitionFragment Object
								(
									[partitions] => Array
										(
											[0] => id
										)
								)
						)
				)
			[last] => 57
			[name] => SqlAnalyzer\Fragments\TableDefFragment Object
				(
					[name] => users
				)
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
	[0] => SqlAnalyzer\Statements\DeleteStatement Object
		(
			[options] => SqlAnalyzer\Fragments\OptionsFragment Object
				(
					[options] => Array
						(
							[1] => LOW_PRIORITY
						)
				)
			[from] => Array
				(
					[0] => SqlAnalyzer\Fragments\FromFragment Object
						(
							[table] => users
							[database] => test
						)
				)
			[where] => Array
				(
					[0] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[condition] => `id`<3
						)
					[1] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[isOperator] => 1
							[condition] => AND
						)
					[2] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[isOperator] => 1
							[condition] => (
						)
					[3] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[condition] => username="Dan"
						)
					[4] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[isOperator] => 1
							[condition] => OR
						)
					[5] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[condition] => username="Paul"
						)
					[6] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[isOperator] => 1
							[condition] => )
						)
				)
			[last] => 29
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
	[0] => SqlAnalyzer\Statements\SelectStatement Object
		(
			[options] => SqlAnalyzer\Fragments\OptionsFragment Object
				(
					[options] => Array
						(
							[1] => ALL
							[3] => Array
								(
									[name] => MAX_STATEMENT_TIME
									[value] => 10
								)
						)
				)
			[expr] => Array
				(
					[0] => SqlAnalyzer\Fragments\SelectExprFragment Object
						(
							[column] => id
						)
					[1] => SqlAnalyzer\Fragments\SelectExprFragment Object
						(
							[alias] => name
							[database] => test
							[table] => users
							[column] => username
						)
				)
			[from] => Array
				(
					[0] => SqlAnalyzer\Fragments\FromFragment Object
						(
							[table] => users
							[database] => test
						)
				)
			[partition] => SqlAnalyzer\Fragments\PartitionFragment Object
				(
					[partitions] => Array
						(
							[0] => p1
							[1] => p2
						)
				)
			[where] => Array
				(
					[0] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[condition] => id>0
						)
				)
			[order] => Array
				(
					[0] => SqlAnalyzer\Fragments\OrderFragment Object
						(
							[column] => username
							[type] => DESC
						)
					[1] => SqlAnalyzer\Fragments\OrderFragment Object
						(
							[column] => id
							[type] => ASC
						)
				)
			[limit] => SqlAnalyzer\Fragments\LimitFragment Object
				(
					[offset] => 2
					[row_count] => 3
				)
			[last] => 67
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
	[0] => SqlAnalyzer\Statements\UpdateStatement Object
		(
			[options] => SqlAnalyzer\Fragments\OptionsFragment Object
				(
				)
			[from] => Array
				(
					[0] => SqlAnalyzer\Fragments\FromFragment Object
						(
							[table] => users
						)
				)
			[set] => Array
				(
					[0] => SqlAnalyzer\Fragments\SetFragment Object
						(
							[column] => username
							[value] => =Dan
						)
				)
			[where] => Array
				(
					[0] => SqlAnalyzer\Fragments\WhereFragment Object
						(
							[condition] => username="Paul"
						)
				)
			[limit] => SqlAnalyzer\Fragments\LimitFragment Object
				(
					[offset] => 2
					[row_count] => 1
				)
			[last] => 28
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
	[0] => SqlAnalyzer\Statements\InsertStatement Object
		(
			[options] => SqlAnalyzer\Fragments\OptionsFragment Object
				(
					[options] => Array
						(
							[1] => LOW_PRIORITY
						)
				)
			[into] => SqlAnalyzer\Fragments\IntoFragment Object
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
					[0] => SqlAnalyzer\Fragments\ValuesFragment Object
						(
							[values] => Array
								(
									[0] => 1
									[1] => Dan
									[2] => 5d41402abc4b2a76b9719d911017c592
								)
						)
					[1] => SqlAnalyzer\Fragments\ValuesFragment Object
						(
							[values] => Array
								(
									[0] => 2
									[1] => Paul
									[2] => 7d793037a0760186574b0282f2f435e7
								)
						)
				)
			[last] => 40
		)
)
```
