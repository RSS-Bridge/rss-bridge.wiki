The `getMaintainer` function returns the name of the maintainer for a bridge.

**Notice:** By default **RSS-Bridge** returns `const MAINTAINER`, so you only have to implement this function if you require different behavior!

```PHP
	public function getMaintainer(){
		return self::MAINTAINER;
	}
```