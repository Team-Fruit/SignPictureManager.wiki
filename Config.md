|Element|Type|Default|Description|
|:-|:-|:-|:-|
|~~config-version~~|int||**Do not change this**|
|limits.offset|int|0|Offset limit|
|limits.size|int|0|Size limit|
|dimBlacklist|String[] (Array of String)|[]|Prohibit placement of SignPicture in dimension|
|sendChatMsg|boolean|true|Sending a chat when trying to place a SignPicture with insufficient permissions|
|lang|String|en_us|Select the lang file<br>If the file does not exist, en_us is applied|