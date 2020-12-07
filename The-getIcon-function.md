The `getIcon` function returns the URI for an icon, used as favicon in feeds.

If no icon is specified by the bridge, RSS-Bridge will use a default location: `static::URI . '/favicon.ico'` (i.e. "https://github.com/favicon.ico") which may or may not exist.

```PHP
	public function getIcon(){
		return static::URI . '/favicon.ico';
	}
```