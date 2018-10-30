RSS-Bridge supports calls via CLI. You can use the same parameters as you would normally use via the URI. Example:

`php index.php action=display bridge=DansTonChat format=Json`

## Required parameters

RSS-Bridge requires a few parameters that must be specified on every call. Omitting these parameters will result in error messages:

### action

This parameter can be set to `list` or `display`.

Value | Description
----- | -----------
`list` | RSS-Bridge returns a JSON formatted list of bridges. Other parameters are ignored.
`display` | RSS-Bridge returns (displays) the feed.

### bridge

This parameter specifies the name of the bridge RSS-Bridge should return feeds from. The name of the bridge equals the class name of the bridges in the ./bridges/ folder without the 'Bridge' prefix. For example: DansTonChatBridge => DansTonChat.

### format

This parameter specifies the format in which RSS-Bridge returns the contents. RSS-Bridge currently supports five formats: `Atom`, `Html`, `Json`, `Mrss`and `Plaintext`.

## Optional parameters

RSS-Bridge supports optional parameters. These parameters are only valid if the options have been enabled in the index.php script.

### _noproxy

This parameter is only available if a proxy server has been specified via `PROXY_URL` and 'PROXY_BYBRIDGE' has been enabled. This is a Boolean parameter that can be set to '1' (true) or '0' (false).

## Bridge parameters

Each bridge can specify its own set of parameters. As in the example above, some bridges don't specify any parameters or only optional parameters that can be neglected. For more details read the `PARAMETERS` definition for your bridge.