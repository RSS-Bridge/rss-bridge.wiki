This section explains the coding style policy for RSS-Bridge with examples and references to external resources. Please make sure your code is compliant before opening a pull request.

RSS-Bridge uses [Travis-CI](https://travis-ci.org/) to validate code quality. You will automatically be notified if issues were found in your pull request. You must fix those issues before the pull request will be merged. Refer to [phpcs.xml](https://github.com/RSS-Bridge/rss-bridge/blob/master/phpcs.xml) for a complete list of policies enforced by Travis-CI.

If you want to run the checks locally, make sure you have [`phpcs`](https://github.com/squizlabs/PHP_CodeSniffer) and [`phpunit`](https://phpunit.de/) installed on your machine and run following commands in the root directory of RSS-Bridge (tested on Debian):

```console
phpcs . --standard=phpcs.xml --warning-severity=0 --extensions=php -p
phpunit --configuration=phpunit.xml --include-path=lib/
```

The following list provides an overview of all policies applied to RSS-Bridge. Find more information on the corresponding Wiki page.

* [Whitespace](Whitespace)
  * [Add a new line at the end of a file](Whitespace#add-a-new-line-at-the-end-of-a-file)
  * [Do not add a whitespace before a semicolon](Whitespace#add-a-new-line-at-the-end-of-a-file)
  * [Do not add whitespace at start or end of a file or end of a line](Whitespace#do-not-add-whitespace-at-start-or-end-of-a-file-or-end-of-a-line)
* [Indentation](Indentation)
  * [Use tabs for indentation](Indentation#use-tabs-for-indentation)
* [Maximum line length](Maximum-line-length)
  * [The maximum line length should not exceed 80 characters](Maximum-line-length#the-maximum-line-length-should-not-exceed-80-characters)
* [Strings](Strings)
  * [Whenever possible use single quoted strings](Strings#whenever-possible-use-single-quote-strings)
  * [Add spaces around the concatenation operator](Strings#add-spaces-around-the-concatenation-operator)
  * [Use a single string instead of concatenating](Strings#use-a-single-string-instead-of-concatenating)
* [Constants](Constants)
  * [Use UPPERCASE for constants](Constants#use-uppercase-for-constants)
* [Keywords](Keywords)
  * [Use lowercase for `true`, `false` and `null`](Keywords#use-lowercase-for-true-false-and-null)
* [Operators](Operators)
  * [Operators must have a space around them](Operators#operators-must-have-a-space-around-them)
* [Functions](Functions)
  * [Parameters with default values must appear last in functions](Functions#parameters-with-default-values-must-appear-last-in-functions)
  * [Calling functions](Functions#calling-functions)
  * [Do not add spaces after opening or before closing bracket](Functions#do-not-add-spaces-after-opening-or-before-closing-bracket)
* [Structures](Structures)
  * [Structures must always be formatted as multi-line blocks](Structures#structures-must-always-be-formatted-as-multi-line-blocks)
* [If-Statement](if-Statement)
  * [Use `elseif` instead of `else if`](if-Statement#use-elseif-instead-of-else-if)
  * [Do not write empty statements](if-Statement#do-not-write-empty-statements)
  * [Do not write unconditional if-statements](if-Statement#do-not-write-unconditional-if-statements)
* [Classes](Classes)
  * [Use PascalCase for class names](Classes#use-pascalcase-for-class-names)
  * [Do not use final statements inside final classes](Classes#do-not-use-final-statements-inside-final-classes)
  * [Do not override methods to call their parent](Classes#do-not-override-methods-to-call-their-parent)
  * [abstract and final declarations MUST precede the visibility declaration](https://github.com/RSS-Bridge/rss-bridge/wiki/Classes#abstract-and-final-declarations-must-precede-the-visibility-declaration)
  * [static declaration MUST come after the visibility declaration](https://github.com/RSS-Bridge/rss-bridge/wiki/Classes#static-declaration-must-come-after-the-visibility-declaration)
* [Casting](Casting)
  * [Do not add spaces when casting](Casting#do-not-add-spaces-when-casting)
* [Arrays](Arrays)
  * [Always use the long array syntax](Arrays#always-use-the-long-array-syntax)

_Important for editors_: Make sure to keep [CONTRIBUTING.md](https://github.com/RSS-Bridge/rss-bridge/blob/master/CONTRIBUTING.md) in sync!