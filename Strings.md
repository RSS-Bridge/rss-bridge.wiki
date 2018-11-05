# Whenever possible use single quote strings

PHP supports both single quote strings and double quote strings. For pure text you must use single quote strings for consistency. Double quote strings are only allowed for special characters (i.e. `"\n"`) or inlined variables (i.e. `"My name is {$name}"`);

<details><summary>Example</summary><div><br>

**Bad**

```PHP
echo "Hello World!";
```

**Good**

```PHP
echo 'Hello World!';
```

</div></details><br>

_Reference_: [`Squiz.Strings.DoubleQuoteUsage`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Squiz/Sniffs/Strings/DoubleQuoteUsageSniff.php)

# Add spaces around the concatenation operator

The concatenation operator should have one space on both sides in order to improve readability.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$text = $greeting.' '.$name.'!';
```

**Good** (add spaces)

```PHP
$text = $greeting . ' ' . $name . '!';
```

</div></details><br>

You may break long lines into multiple lines using the concatenation operator. That way readability can improve considerable when combining lots of variables.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$text = $greeting.' '.$name.'!';
```

**Good** (split into multiple lines)

```PHP
$text = $greeting
. ' '
. $name
. '!';
```

</div></details><br>

_Reference_: [`Squiz.Strings.ConcatenationSpacing`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Squiz/Sniffs/Strings/ConcatenationSpacingSniff.php)

# Use a single string instead of concatenating

While concatenation is useful for combining variables with other variables or static text. It should not be used to combine two sets of static text. See also: [Maximum line length](Maximum-line-length)

<details><summary>Example</summary><div><br>

**Bad**

```PHP
$text = 'This is' . 'a bad idea!';
```

**Good**

```PHP
$text = 'This is a good idea!';
```

</div></details><br>

_Reference_: [`Generic.Strings.UnnecessaryStringConcat`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Generic/Sniffs/Strings/UnnecessaryStringConcatSniff.php)