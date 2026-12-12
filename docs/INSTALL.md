# Installing nf-multichar-nametag

## Before you start

- A FiveM server (FXServer) for GTA V
- OneSync
- [oxmysql](https://github.com/overextended/oxmysql) with a MySQL / MariaDB database
- Qbox, or standalone mode

Start every required resource **before** `nf-multichar-nametag` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf-multichar-nametag` folder into your server's `resources` folder. Do not rename it.
3. Tables are created by the script.
4. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf-multichar-nametag
   ```
5. On Qbox, set `useExternalCharacters = true` in `qbx_core/config/client.lua`.
6. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf-multichar-nametag` and the requirements are running.

[Back to the overview](../README.md)
