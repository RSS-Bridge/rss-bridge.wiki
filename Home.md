**RSS-Bridge** is free and open source software for generating ATOM or RSS feeds from websites which don't have one. It is written in PHP and intended to run on a Web server.

# Goals of the project

**RSS-Bridge** aims at sites that:

  - don't provide public accessible ATOM or RSS feeds
  - force their users to subscribe to e-mail notifications
  - force their users to use their own proprietary APIs
  - require their users to come back on a regular basis in order to check for new content

**RSS-Bridge** will generate feeds based on "bridges" that are developed for any site. Those bridges will collect data and extract all necessary information which is then converted into various feed formats like ATOM or RSS.

# Requirements

**RSS-Bridge** requires a Web server with:

  - PHP 5.4 (or higher)
  - `openssl` extension enabled in PHP configuration (`php.ini`)

# How can I contribute?

There are many things you can do to contribute to **RSS-Bridge** as developer or as user without any knowledge in PHP or (web) development. Here are a few things:

- Share **RSS-Bridge** with your friends (Twitter, Facebook, ..._you name it_...)
- Report broken bridges or bugs [here](https://github.com/RSS-Bridge/rss-bridge/issues)
- Request new features or propose ideas (via [Issues](https://github.com/RSS-Bridge/rss-bridge/issues))
- Discuss bugs, features, ideas or [issues](https://github.com/RSS-Bridge/rss-bridge/issues)
- Add new bridges or improve the API
- Improve documentation (this Wiki)
- Host **RSS-Bridge** :sparkling_heart: