The `getURI` function returns the base URI for a bridge.

**Notice:** By default **RSS-Bridge** returns `const URI`, so you only have to implement this function if you require different behavior!

```PHP
	public function getURI(){
		return self::URI;
	}
```