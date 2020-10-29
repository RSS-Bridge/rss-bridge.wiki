**RSS-Bridge** requires either of the following:

## A Web server* with:

  - PHP 5.6 (or higher) => (Read [this](RSS-Bridge-on-PHP-5.4) for PHP 5.4)
  - [`openssl`](https://secure.php.net/manual/en/book.openssl.php) extension
  - [`libxml`](https://secure.php.net/manual/en/book.libxml.php) extension (enabled by default, see [PHP Manual](http://php.net/manual/en/libxml.installation.php))
  - [`mbstring`](https://secure.php.net/manual/en/book.mbstring.php) extension
  - [`simplexml`](https://secure.php.net/manual/en/book.simplexml.php) extension
  - [`curl`](https://secure.php.net/manual/en/book.curl.php) extension
  - [`json`](https://secure.php.net/manual/en/book.json.php) extension
  - [`filter`](https://secure.php.net/manual/en/book.filter.php) extension
  - [`sqlite3`](http://php.net/manual/en/book.sqlite3.php) extension (only when using SQLiteCache)

Enable extensions by un-commenting the corresponding line in your PHP configuration (`php.ini`).

*If you do not have your own web server, you can [create one](Web-server-links) in about five minutes for free.

## A Linux server with:

 - Docker server configured (Any recent version should do)
 - 100MB of disk space

To setup RSS Bridge using Docker, see the [Docker Guide](Docker) on installing RSS Bridge.