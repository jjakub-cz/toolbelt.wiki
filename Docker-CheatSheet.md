Rychlý `docker` commands cheatsheet.

## Basic

* kontejnery:
  * `docker ps` - seznam POUZE běžíchc kontejnerů
  * `docker ps -a` - seznam VŠECH kontejnerů (tedy i zastavených)
    * `alias dckrp-ls='sudo docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"`
      > patří třeba do `.bashrc` jako quick alias s nějakým hezkým formátováním a změnou výstupu pro standartní `docker ps -a`
* images:
  * 'docker image ls' - seznam všech image v systému
* ostatní:
  * `docker <image|container|volume|network> ls` - seznam
  * `docker <image|container|volume|network> inspect <name*>` - inspekce
  * `docker system df` - statistiky dockeru

> `*` wildcard working 😄

## Logy

* kompletní logy z kontejneru:
  * `docker logs <container-name>` nebo alternativně s `-f` (=follow) `docker logs -f <container-name>`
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

## Inside kontejner

Následujícím příkazem "vstoupíme" do běžícího kontejneru k případné inspekci "vnitřku":

`docker exec -ti <container-name> /bin/bash`

> Pokud v daném kontejneru není k dispozici `/bin/bash` tak můžeme využít klasický `sh` (=shell)

> Pozor, kontejnery jsou stateless = provedené změn **nepřežijí** restart kontejneru!

## BusyBox

> Jedná se o jednoduchý image, který poskytuje mnoho basic toolů pro debug, například komunikace mezi kontejnery na stejné síti apod. (curl třeba)

`docker run -it --rm busybox`

## Danger zone

Následující příkazy mohou (MAJÍ!!!) destruktivní charakter. Čistí systém od **nepoužívaných** věcí:
* `docker image prune`
* `docker container prune`
* `docker volume prune` - **VYSOCE NEBEZPEČNÉ !!!**
* `docker network prune`
* `docker builder prune`
