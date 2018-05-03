This page provides a collection of frequently asked questions and their answers. Please check this page before opening a new Issue :revolving_hearts:

* [Why is my bridge not showing new contents?](#why-is-my-bridge-not-showing-new-contents)
* [How can I make a bridge update more frequently?](#how-can-i-make-a-bridge-update-more-frequently)

## Why is my bridge not showing new contents?
RSS-Bridge creates a cached version of your contents to reduce the amount of useless traffic. The cached version is created on the first request and served for any subsequent requests. After some time the cached version gets deleted and new content is loaded. The cache duration is bridge specific and can last anywhere between five minutes and 24 hours.

You can specify a custom cache timeout if this option is enabled on the server. See *Customizations* below for more information.

## How can I make a bridge update more frequently?
You can only do that if you are hosting the RSS-Bridge instance:
- Enable `CUSTOM_CACHE_TIMEOUT` on [index.php](https://github.com/RSS-Bridge/rss-bridge/blob/master/index.php#L24);
- Eventually, specify the timeout on each bridge by modifying `CACHE_TIMEOUT` constant in the relevant bridge file (e.g [here](https://github.com/RSS-Bridge/rss-bridge/blob/master/index.php#L24) for Twitter).