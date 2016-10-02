The debug mode enables error reporting and prevents loading data from the cache. The cache will still be written to disk!

To enable debug mode, create an empty file named `DEBUG` in the root directory (next to `index.php`).

You can limit the debug mode to certain clients by writing the IP addresses into the DEBUG file (one per line).

**Notice:** The whitelist still applies!

RSS-Bridge will give you a visual feedback when `DEBUG` mode is active:

[[https://cloud.githubusercontent.com/assets/5776685/19022134/fac1bfce-88d0-11e6-8a63-aeb4de9895d5.png]]
