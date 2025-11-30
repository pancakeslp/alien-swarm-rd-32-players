
########################################################
## (1) install STEAMCMD
########################################################

install dedicated server somewhere
if you use steam CMD assume it doesn't honour the path you set
it will just use steamapps local to it

Get it via
https://developer.valvesoftware.com/wiki/SteamCMD

Extract it somewhere like
```
cd /d/Games/steamcmd
./steamcmd.exe
```


| Appid  | App                        |
|--------|----------------------------|
| 563560 | Alien Swarm RD             |
| 582400 | Alien Swarm RD Dedi server |

In STEAMCMD
```
force_install_dir "D:\Games\alien-swam-rd-server\"

login anonymous

app_update 563560
app_update 563560 validate

## workshop stuff in in exec.cfg
## workshop_download_item {AppID} {WorkshopID}
# workshop_download_item 563560 3109758185

quit
```




########################################################
## (2) cfg
########################################################

```
cp ./workshop.cfg /d/Games/alien-swam-rd-server/reactivedrop/cfg/workshop.cfg
```