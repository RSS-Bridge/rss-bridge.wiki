# Use PascalCase for class names

Class names must be written in [PascalCase](http://wiki.c2.com/?PascalCase).

<details><summary>Example</summary><div><br>

**Bad**

```PHP
class mySUPERclass { ... }
```

**Good**

```PHP
class MySuperClass { ... }
```

</div></details><br>

_Reference_: [`PEAR.NamingConventions.ValidClassName`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/PEAR/Sniffs/NamingConventions/ValidClassNameSniff.php)

# Do not use final statements inside final classes

Final classes cannot be extended, so it doesn't make sense to add the final keyword to class members.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
final class MyClass {
    final public function MyFunction() {

    }
}
```

**Good** (remove the final keyword from class members)

```PHP
final class MyClass {
    public function MyFunction() {

    }
}
```

</div></details><br>

_Reference_: [`Generic.CodeAnalysis.UnnecessaryFinalModifier`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Generic/Sniffs/CodeAnalysis/UnnecessaryFinalModifierSniff.php)

# Do not override methods to call their parent

It doesn't make sense to override a method only to call their parent. When overriding methods, make sure to add some functionality to it.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
class MyClass extends BaseClass {
    public function BaseFunction() {
        parent::BaseFunction();
    }
}
```

**Good** (don't override the function)

```PHP
class MyClass extends BaseClass {

}
```

</div></details><br>

_Reference_: [`Generic.CodeAnalysis.UselessOverridingMethod`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Generic/Sniffs/CodeAnalysis/UselessOverridingMethodSniff.php)

# abstract and final declarations MUST precede the visibility declaration

When declaring `abstract` and `final` functions, the visibility (scope) must follow after `abstract` or `final`.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
class MyClass extends BaseClass {
    public abstract function AbstractFunction() { }
    public final function FinalFunction() { }
}
```

**Good** (`abstract` and `final` before `public`)

```PHP
class MyClass extends BaseClass {
    abstract public function AbstractFunction() { }
    final public function FinalFunction() { }
}
```

</div></details><br>

_Reference_: [`PSR2.Methods.MethodDeclaration`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/PSR2/Sniffs/Methods/MethodDeclarationSniff.php)

# static declaration MUST come after the visibility declaration

The `static` keyword must come after the visibility (scope) parameter.

<details><summary>Example</summary><div><br>

**Bad**

```PHP
class MyClass extends BaseClass {
    static public function StaticFunction() { }
}
```

**Good** (`static` after `public`)

```PHP
class MyClass extends BaseClass {
    public static function StaticFunction() { }
}
```

</div></details><br>

_Reference_: [`PSR2.Methods.MethodDeclaration`](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/PSR2/Sniffs/Methods/MethodDeclarationSniff.php)