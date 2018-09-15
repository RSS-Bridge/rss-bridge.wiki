The `getName` function returns the name of a bridge.

**Notice:** By default **RSS-Bridge** returns `const NAME`, so you only have to implement this function if you require different behavior!

```PHP
	public function getName(){
		return self::NAME;
	}
```