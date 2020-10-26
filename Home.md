#### Prerequisites

* git for Windows
* Docker for Windows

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

```bash
cp docker-compose-windows.yml docker-compose.yml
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

#### Configure

```bash
cp nginx/ifcbdb.conf.example nginx/ifcbdb.conf
cp ifcbdb/ifcbdb/local_settings.py.example ifcbdb/ifcbdb/local_settings.py
```

#### Initialize

```bash
docker-compose up -d
```

*wait*

```bash
winpty docker exec -it ifcbdb python manage.py migrate
winpty docker exec -it ifcbdb python manage.py collectstatic
```

#### Running

Bringing up

```bash
docker-compose up -d
```

Dashboard will respond at `localhost:8000`

Bringing down (do this before reboot/shutdown/sleep)

```bash
docker-compose down
```

#### Managing data

Put your data under `ifcb_data`. The root path of that when specifying a data location in the dashboard is `/data`
