# Zabbix 8.0 LTS v Debianu 13

**Jan Višek**, 3.I

![Zabbix 8](Images/pigeon.png)

Repozitář obsahuje automatizované nasazení monitorovacího serveru Zabbix 8.0 LTS. Celé prostředí se postaví jedním příkazem `vagrant up`: Vagrant vytvoří virtuální stroj s Debianem 13 a dva shell skripty v něm nainstalují a nakonfigurují databázi, server, webové rozhraní i agenta.

## Rychlý start

Požadavky: VirtualBox, Vagrant, přístup na internet a asi 4 GB volné paměti.

```sh
vagrant up           # postaví VM a spustí instalaci
vagrant ssh          # vstup do VM
vagrant provision    # znovu spustí skripty (idempotentně)
```

Po dokončení otevři **http://127.0.0.1:8080/zabbix/**. Port 80 z VM je vystaven pouze na loopbacku hostitele.

Uživatel je `Admin`. Heslo je náhodně vygenerované a leží ve VM:

```sh
sudo cat /var/lib/zabbix-install/admin-password
```

## Konfigurace VM

| Parametr | Hodnota |
|---|---|
| Box | `bento/debian-13` |
| Hostname | `debian13-visek` |
| Název VM ve VirtualBoxu | `spos-zabbix8-debian13-visek` |
| Procesory / paměť | 2 / 4096 MB |
| Port | 80 (VM) → 127.0.0.1:8080 (hostitel) |

## Co dělají skripty

### `scripts/install-zabbix-server.sh`

Postaví samotný server:

1. Přidá repozitář Zabbix 8.0 pro Debian 13 a zkontroluje, že se nainstalovala verze 8.0.
2. Nainstaluje MariaDB, Zabbix server, frontend (Apache + PHP), SQL skripty a Agent 2.
3. Vygeneruje náhodné heslo k databázi a uloží ho do `/var/lib/zabbix-install/db-password`.
4. Vytvoří databázi `zabbix` (utf8mb4) a stejnojmenného uživatele s právy jen k této databázi.
5. Naimportuje schéma, ale jen pokud tabulka `dbversion` ještě neexistuje.
6. Doplní přihlašovací údaje do `zabbix_server.conf` a vytvoří `zabbix.conf.php`, takže se nemusí procházet instalační průvodce.
7. Nastaví Agent 2 na komunikaci se serverem na 127.0.0.1 (hostname `debian13-visek`).
8. Zapne a spustí všechny služby; v záhlaví webu je název serveru **Jan Višek · Debian 13 · Zabbix 8**.

### `scripts/configure-hosts.sh`

Pracuje přes Zabbix API:

- vytvoří skupinu `SPOS Lab`,
- přidá lokální host `debian13-visek` se šablonou `Linux by Zabbix agent`,
- naimportuje host `sposdk.cz` ze souboru `Zabbix/export/sposdk.cz_hosts.yaml`,
- nahradí výchozí heslo účtu `Admin` náhodným.

## Správa hesel

Žádné heslo není v repozitáři. Vznikají až při prvním průchodu provisioningu a jsou v adresáři `/var/lib/zabbix-install/` (přístup jen pro roota):

- `db-password` – databázový účet `zabbix`
- `admin-password` – webový účet `Admin`

Při opakovaném `vagrant provision` se existující hesla znovu použijí.

## Importovaný host sposdk.cz

Export původně pocházel ze Zabbixu 7.0, proto jsem v něm změnil:

- verzi formátu z `7.0` na `8.0`,
- definici rozhraní (`type: ZABBIX`, `ip: 127.0.0.1`, `port: 10050`), aby šablona měla zdroj dat.

Platnost certifikátu měří lokální Agent 2 a cílová doména je určena makrem `{$CERT.WEBSITE.HOSTNAME}`.

## Ověření funkčnosti

```sh
vagrant ssh
systemctl is-active mariadb zabbix-server zabbix-agent2 apache2
zabbix_server -V
zabbix_agent2 -V
zabbix_agent2 -t 'web.certificate.get[sposdk.cz,443]'
```

Ve webu pak v **Monitoring → Latest data** zkontroluj hosty `debian13-visek` a `sposdk.cz`.

## Screenshoty

Webové rozhraní Zabbixu s mým názvem serveru:

![Webové rozhraní Zabbixu](Images/web.png)

Lokální host `debian13-visek` a jeho data:

![Host debian13-visek](Images/debian.png)

Kontrola certifikátu `sposdk.cz`:

![Host sposdk.cz](Images/sposdk.png)

Stav služeb ve virtuálním serveru:

![Aktivní služby](Images/active.png)

## Na co jsem narazil

- `zabbix_agent2 -V | head -1` ukončoval skript kvůli `pipefail` a SIGPIPE, proto je tam `sed -n 1p`.
- Bez přesměrování portu 80 ve Vagrantfile se web z hostitele nedal otevřít.
- Frontend se k databázi nepřipojil s prázdným heslem, proto má DB uživatel náhodné heslo, které skript zapíše i do `zabbix.conf.php`.
- Pokud na hostiteli už port 8080 používá jiná VM, je potřeba ji zastavit (`vagrant halt`).

## Zdroje

- https://www.zabbix.com/download
- https://www.zabbix.com/documentation/8.0/en/manual/installation/install/packages
- https://www.zabbix.com/documentation/8.0/en/manual/installation/requirements