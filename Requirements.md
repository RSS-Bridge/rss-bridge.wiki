**RSS-Bridge** requires a Web server* with:

  - PHP 5.6 (or higher) => (Read [this](RSS-Bridge-on-PHP-5.4) for PHP 5.4)
  - `openssl` extension
  - `libxml` extension (enabled by default, see [PHP Manual](http://php.net/manual/en/libxml.installation.php))
  - `mbstring` extension
  - `simplexml` extension
  - `curl` extension
  - `allow_url_fopen` enabled (`On` or `1`)

Enable extensions by un-commenting the corresponding line in your PHP configuration (`php.ini`).

*If you do not have your own web server, you can [create one](Web-server-links) in about five minutes for free.