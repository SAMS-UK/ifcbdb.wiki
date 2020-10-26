## IFCB Dashboard installation steps (Ubuntu 18)

#### Prerequisites

* git
* Docker

Some familiarity with git and [Docker](https://www.docker.com/), especially `docker-compose`

#### Clone repos

Run all commands in git bash.

Choose an installation directory and cd to it

```bash
git clone https://github.com/WHOIGit/ifcbdb
cd ifcbdb
git clone https://github.com/joefutrelle/pyifcb
```

#### Configure docker-compose

Edit the file if needed:
```bash
vim docker-compose.yml
```

#### Build and create volumes

```bash
docker-compose build
```

Note that this takes a long time and downloads a lot of stuff.

```bash
docker volume create ifcbdb_static
docker volume create ifcbdb_pg_data
```
check that the volumes were created:

```bash
docker volume ls
```
#### Configure

Check nginx settings:

```bash
vim nginx/ifcbdb.conf
vim ifcbdb/ifcbdb/local_settings.py
vim ifcbdb/ifcbdb/settings.py
```

and Django settings:

```bash
vim ifcbdb/ifcbdb/local_settings.py
vim ifcbdb/ifcbdb/settings.py
```

#### Create an admin user

```bash
docker exec -it ifcbdb python manage.py createsuperuser
```

#### Initialize

```bash
docker-compose up -d
```

*wait*

```bash
docker exec -it ifcbdb python manage.py migrate
docker exec -it ifcbdb python manage.py collectstatic
```

#### Running

Bringing up

```bash
docker-compose up -d
```

Dashboard will respond at `host_name:9000`

Bringing down (do this before reboot/shutdown/sleep)

```bash
docker-compose down
```

#### Managing data

Put your data under `ifcb_data`. The root path of that when specifying a data location in the dashboard is `/data`
