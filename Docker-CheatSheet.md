Rychlý `docker` commands cheatsheet.

# Basic

* kontejnery:
  * `docker ps` - seznam POUZE běžících kontejnerů
  * `docker ps -a` - seznam VŠECH kontejnerů (tedy i zastavených)
    * `alias dckrp-ls='docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"`
      > patří třeba do `.bashrc` jako quick alias s nějakým hezkým formátováním a změnou výstupu pro standartní `docker ps -a`
* images:
  * `docker image ls` - seznam všech image v systému
* ostatní:
  * `docker <image|container|volume|network> ls` - seznam
  * `docker <image|container|volume|network> inspect <name>` - inspekce
  * `docker system df` - statistiky dockeru

## `docker run`

```bash
docker run -it -d -p 8080:80 --name nginx nginx:latest
```

Co znamenají jednotlivé parametry
* `-it` - interactive, resp.:
  * `-i` - interactive
  * `-t` - přístup k TTY (_konzoli_)
  * `-d` - detached
  * `-p` - port
  * `--name` název pro kontejner

# Logy

* kompletní logy z kontejneru:
  * `docker logs <container-name>` nebo alternativně s `-f` (=follow) `docker logs -f <container-name>`
* error.log:
  * `docker logs -f <container-name> 1>/dev/null`
* access.log:
  * `docker logs -f <container-name> 2>/dev/null`

> Záleží na tom, kam aplikace loguje (stdout vs stderr).

## Systémové logy dockeru

```bash
journalctl -u docker -f
```

## Exit code

`docker inspect -f '{{.State.ExitCode}}' <container-name>`

**Obvykle**:
* `0` = korektní ukončení (ale v produkci „korektní exit“ často stejně problém)
* `1` = obecná chyba (config, runtime error, missing env, špatný argument)
* `126` = příkaz existuje, ale nejde spustit (permissions)
* `127` = command not found (špatný entrypoint/cmd)
* `137` = SIGKILL (často OOM kill, ale může být i ruční kill)
* `139` = segfault

## Restart loop

* pohled přes _compose stack_
  ```bash
  docker compose ps
  docker compose logs --tail 200
  ```
* pohled přes  docker
  ```bash
  docker ps -a --no-trunc
  docker inspect -f '{{.State.Status}} {{.RestartCount}} {{.State.ExitCode}}' <container>
  ```

## OOM (Out Of Memory)

```bash
docker inspect -f '{{.State.OOMKilled}}' <container>
```

Často pak `ExitCode 137` + `OOMKilled true`. Prověřit limity pro kontejner a logy.


# Composing

Zpravidla provoz docker kontejnerů je řízen pres `compose` soubory. Zde výčet toho nejrelevantnějšího.

> Vycházíme z předpokladu, že jsme v konzoli nanavigováni do adresáře s odpovídajícím _compose stackem_.

* `docker compose up -d` - start
  * `--force-recreate` - vynutí rebuild celého stacku
* `docker compose down` - stop
* `docker compose ps` - obdoba výše uvedeného (běžící kontejnery), ale pouze na základě _compose stacku_
* `docker compose logs -f` - opět, pouze logy ALE celého _compose stacku_
  * `--tail 200`
* `docker compose config` - print finálního _compose stacku_ po aplikaci `.env`, rozbalení anchor/extends atd.

# Docker a sítě

* bridge = default, NAT
* host = dostane IP hosta, žádný NAT
* none = nic

```bash
docker network inspect <nazev_site>
docker network create my_network

# nebo s vlastní konfigurací IP
docker network create \
  --driver bridge \
  --subnet 172.30.0.0/16 \
  --gateway 172.30.0.1 \
  my_network

docker run -d --network my_network nginx
docker network connect my_network container_name
```

# Statistiky a metriky

* overall nad kontejnerem:
  * `docker stats <container-name>`
* watch nad systémovými metrikami "zevnitř" (pokud jsou, mohou být jinde):
  * `watch -n1 "docker exec <container-name> cat /sys/fs/cgroup/memory.stat"`
  * `watch -n1 "docker exec <container-name> cat /sys/fs/cgroup/cpu.stat"`

# Inside kontejner

Následujícím příkazem "vstoupíme" do běžícího kontejneru k případné inspekci "vnitřku":

`docker exec -ti <container-name> /bin/bash`

> Pokud v daném kontejneru není k dispozici `/bin/bash` tak můžeme využít klasický `sh` (=shell)

> Pozor, kontejnery jsou stateless = provedené změny standartně **nepřežijí** restart kontejneru! Persistentní změny nutno přes volumes.

# Handy

* `docker cp <container>:/path ./` kopírování z/do (dle pořadí) kontejneru.

# BusyBox

> Jedná se o jednoduché image, které poskytují mnoho basic toolů pro debug, například komunikace mezi kontejnery na stejné síti apod.

* `docker run -it --rm busybox`
* `docker run -it --rm alpine sh`


# Danger zone

Následující příkazy mohou (MAJÍ!!!) destruktivní charakter. Čistí systém od **nepoužívaných** věcí:
* `docker image prune`
  * `docker image prune -a` - agresivnější varianta
* `docker container prune`
* `docker network prune`
* `docker builder prune`
* `docker volume prune` - **VYSOCE NEBEZPEČNÉ !!!**
* `docker system prune` - **VYSOCE NEBEZPEČNÉ !!! ^10000** protože čistí **vše** výše uvedené.

---

# Handy výpis

```bash
dckrp_ls() {
  docker ps -aq \
  | xargs docker inspect \
  | jq -r '
    ["ID","Name","Status","Ports","ComposeFiles"],
    (.[] | [
      .Id[0:12],
      .Name[1:],
      .State.Status,
      (
        (.NetworkSettings.Ports // {}) as $p
        | if ($p|length) == 0 then "-"
          else ($p | to_entries
                | map(
                    if (.value == null) then "\(.key)->-"
                    else "\(.key)->\(.value | map(.HostPort) | join(","))"
                    end
                  )
                | join(",")
               )
          end
      ),
      (.Config.Labels["com.docker.compose.project.config_files"] // "-")
    ]) | @tsv
  ' \
  | awk 'NR==1{print; next} {print | "sort -k2,2"}' \
  | column -t -s $'\t'
}
```