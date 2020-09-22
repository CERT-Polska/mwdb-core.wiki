## Prequisites

MWDB was tested on Debian-based Linux distributions, but should work as well on other distros.

For production environments, you need to install:

- **PostgreSQL database** (https://www.postgresql.org/download/linux/debian/)
- **python-ssdeep library dependencies for Python 3** (https://python-ssdeep.readthedocs.io/en/latest/installation.html#id9) 

Optionally you can install:

- **Docker engine and Docker-Compose** if you want to use Docker-based setup (https://docs.docker.com/engine/install/)
- **Redis database** needed by extra features like rate-limiting (https://redis.io/topics/quickstart)

It's highly recommended to make a [virtualenv](https://docs.python.org/3/library/venv.html#module-venv) for local MWDB installation:

```
# Create virtual environment
~/mwdb$ python3 -m venv venv

# Activate virtual environment
~/mwdb$ ./venv/bin/activate

(venv) ~/mwdb$
```

**Hints for first setup:**  If you are a bit overwhelmed with setting up PostgreSQL database and you are looking for more rapid method to setup mwdb-core just for testing: go to the [Alternative setup using Docker-Compose](#Alternative-setup-using-Docker-Compose).

You can also setup temporary PostgreSQL database container using Docker image

```
docker run -d --name mwdb-postgres -e POSTGRES_DB=mwdb -e POSTGRES_USER=mwdb -e POSTGRES_PASSWORD=mwdb -p 127.0.0.1:54322:5432 postgres
```

The connection string is: `postgresql://mwdb:mwdb@127.0.0.1:54322/mwdb`

## Installation & Configuration

The recommended installation method is pip:

```
pip install mwdb-core
```

After installing `mwdb-core` package, let's start with `mwdb-core` command:

```
$ mwdb-core

[!] Wrong MWDB configuration.

Use 'mwdb-core configure' to setup your MWDB instance.

Usage: mwdb-core [OPTIONS] COMMAND [ARGS]...

  MWDB malware database

Options:
  --help  Show this message and exit.

Commands:
  configure  Configure MWDB instance
  db         Perform database migrations.
  routes     Show the routes for the app.
  run        Run a development server.
  shell      Run a shell in the app context.
```

Then, use `mwdb-core configure` to provide first configuration for your MWDB server.

```
$ mwdb-core configure

Where do you want to place MWDB local files?

1) Global directories (/var/lib/mwdb, /etc/mwdb)
2) Local user directory (/home/steve/.mwdb)
3) Current directory
: 3
```

For first installation we recommend to install everything in local folder via `3` option. If you want to install MWDB system-wide or locally for user: choose `1` or `2`. 

Then, type connection string for PostgreSQL database. Database must be online and reachable at the time of configuration. After that, you will be asked for path for uploads and instance base URL. If default value is just ok, press Enter:

```
PostgreSQL database connection string [postgresql://localhost/mwdb]:
Uploads storage path [./uploads]: 
Base public URL of Malwarecage service [http://127.0.0.1]: 
```

Depending on the installation type, your configuration will be stored in `mwdb.ini` file and can be changed any time you want:

```
[+] Configuration stored in ./mwdb.ini file!
```

After storing the configuration, the `configure` command will initialize database schema:

```
[+] Configuration already initialized... skipping
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade  -> 2e692ea445a1, Initial version
...
Provide password for Malwarecage 'admin' account:
Repeat password: 
```

Finally, you will be asked asked for admin account password that will be used on first login.

```
MWDB configured successfully!

Use 'mwdb-core run' to run the server.
```

And you are done! `run` command will start the Flask server:
```
$ mwdb-core run
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

Your MWDB instance will be available on port 5000 (use `--port` to change that): http://127.0.0.1:5000/

> **Warning:** Remember to run `mwdb-core configure` after each version upgrade to apply database migrations

## Alternative setup using Docker Compose

The quickest way setup MWDB is to just clone the repository and use Docker-Compose. We recommend this method **only for testing** because it can be a bit more difficult to install extensions and integrate with other services. If you deal with it: MWDB instance configured that way is production-ready.

1. Clone the mwdb-core repository
```
git clone https://github.com/CERT-Polska/mwdb-core.git
```
2. Go to the `mwdb-core` directory and generate initial configuration using `./gen_vars.sh` script. This will create `postgres-vars.env` and `mwdb-vars.env`. 
3. In `mwdb-vars.env` you can find your "admin" account password:
```
...
MWDB_ADMIN_PASSWORD=a2a88a24999f9648c13d429ee195f2657a50
``` 
4. Build and run Docker-Compose environment
```
$ docker-compose build
$ docker-compose run -d
```
Your MWDB instance will be available on default HTTP port (80): http://127.0.0.1/

## Alternative setup using uwsgi + nginx

TBD
