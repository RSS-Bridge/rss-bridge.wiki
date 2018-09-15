The `getDescription` function returns the description for a bridge.

**Notice:** By default **RSS-Bridge** returns the contents of `const DESCRIPTION`, so you only have to implement this function if you require different behavior!

```PHP
	public function getDescription(){
		return self::DESCRIPTION;
	}
```
