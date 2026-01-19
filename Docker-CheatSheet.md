Rychlý `docker` commands cheatsheet.

## basic

* `docker ps -a` - seznam běžících kontejnerů
  * `alias dckrp-ls='sudo docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"`
    > patří třeba do `.bashrc` jako quick alias s nějakým hezkým formátováním a změnou výstupu pro standartní `docker ps -a`
* `docker <image|container|volume|network> inspect <name>` - inspekce
* `docker system df`