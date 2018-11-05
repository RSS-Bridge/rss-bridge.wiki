# Parameters with default values must appear last in functions

It is considered good practice to make parameters with default values last in function declarations.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
function showTitle($duration = 60000, $title) { ... }
```

**Good**

```PHP
function showTitle($title, $duration = 60000) { ... }
```

</div></details><br>

_Reference_: [`PEAR.Functions.ValidDefaultValue`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/PEAR/Sniffs/Functions/ValidDefaultValueSniff.php)

# Calling functions

Function calls must follow a few rules in order to maintain readability throughout the project:

**Do not add whitespace before the opening parenthesis**

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$result = my_function ($param);
```

**Good**

```PHP
$result = my_function($param);
```

</div></details><br>

**Do not add whitespace after the opening parenthesis**

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$result = my_function( $param);
```

**Good**

```PHP
$result = my_function($param);
```

</div></details><br>

**Do not add a space before the closing parenthesis**

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$result = my_function($param );
```

**Good**

```PHP
$result = my_function($param);
```

</div></details><br>

**Do not add a space before a comma**

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$result = my_function($param1 ,$param2);
```

**Good**

```PHP
$result = my_function($param1, $param2);
```

</div></details><br>

**Add a space after a comma**

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$result = my_function($param1,$param2);
```

**Good**

```PHP
$result = my_function($param1, $param2);
```

</div></details><br>

_Reference_: [`Generic.Functions.FunctionCallArgumentSpacing`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Generic/Sniffs/Functions/FunctionCallArgumentSpacingSniff.php)

# Do not add spaces after opening or before closing bracket

Parenthesis must tightly enclose parameters.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
if( $condition ) { ... }
```

**Good**

```PHP
if($condition) { ... }
```

</div></details><br>

_Reference_: [`PSR2.ControlStructures.ControlStructureSpacing`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/PSR2/Sniffs/ControlStructures/ControlStructureSpacingSniff.php)