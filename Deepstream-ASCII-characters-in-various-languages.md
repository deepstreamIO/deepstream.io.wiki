Deepstream depends on two ASCII print-control [characters](https://deepstream.io/info/messagestructure/index.html) to parse messages. Since they are invisible on the screen, here's a cheatsheet for various languages for when you're trying to parse them raw:

| Language      | Message Separator Character | Part Separator Character |
| :-------------: |:-------------:| :-----:|
| ASCII Character Code | 30 (`^^`) | 31 (`^_`) |
| JavaScript | `String.fromCharCode(30)` | `String.fromCharCode(31)` |
| Go (golang) | `string(byte(30))` | `string(byte(31))` |

######References:
1. [Wikipedia ASCII chart](https://en.wikipedia.org/wiki/ASCII#ASCII_control_code_chart)
2. [deepstream.io-client-js](https://github.com/deepstreamIO/deepstream.io-client-js/blob/405006817a36624354703a0f554cc4a359d7d6fd/src/constants/constants.js#L10..L11)