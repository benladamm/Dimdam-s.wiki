The advantage of this loader is that it allows you to load files in infinite subfolders.
To use the package's ``loader`` function you must first declare ``loader``:
```js
const { loader } = require("dimdams")
```
now to load files from a folder you just have to define the client and the folder:
```js
loader(client, "path")
```
you must replace ``client`` with your client and ``path`` with the path of the folder to load.

Exemple:
```js
const { Client, GatewayIntentBits } = require('discord.js');
const client = new Client({ intents: [GatewayIntentBits.Guilds] });
const { loader } = require("dimdams")

let path = "your path"
loader(client, path)

client.login(TOKEN);
```
what will get you:
![Capture d’écran 2023-01-01 151948](https://user-images.githubusercontent.com/121732172/210186679-52c8efbc-a1d7-4d20-9d5e-3d24774fee12.png)
