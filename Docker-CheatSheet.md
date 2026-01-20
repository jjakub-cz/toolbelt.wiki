Rychlý `docker` commands cheatsheet.

## Basic

* `docker ps -a` - seznam běžících kontejnerů
  * `alias dckrp-ls='sudo docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"`
    > patří třeba do `.bashrc` jako quick alias s nějakým hezkým formátováním a změnou výstupu pro standartní `docker ps -a`
* `docker <image|container|volume|network> inspect <name>` - inspekce
* `docker system df`

## Logy

* error.log:
  * `docker logs -f <container-name> 1>/dev/null`
* access.log:
  * `docker logs -f <container-name> 2>/dev/null`

## Statistiky a metriky

* overall nad kontejnerem:
  * `docker stats <container-name>`
* watch nad systémovými metrikami "zevnitř" (pokud jsou, mohou být jinde):
  * `watch -n1 "docker exec <container-name> cat /sys/fs/cgroup/memory.stat"`
  * `watch -n1 "docker exec <container-name> cat /sys/fs/cgroup/cpu.stat"`
