# Ixora cookbook

This repository holds example agents and teams for [Ixora](https://github.com/ixora-ai/ixora), an agent runtime for databases. Each folder is one complete manifest: an `agent.md` or a `team.md`, whose YAML front matter holds the settings, database sources and SQL tools, and whose body is the instructions. You apply a folder to an Ixora instance with the `ixora` CLI.

The manifests use the `ixora/v3` format, which is not in a released version of Ixora yet.

IBM i examples are in their own repository, [ixora-ai/ibmi-examples](https://github.com/ixora-ai/ibmi-examples).

## The examples

| Folder | Database | What it shows |
|---|---|---|
| [postgres/postgres-sales](postgres/postgres-sales) | Postgres `shop` | SQL tools of its own, prebuilt Toolbox toolsets, and a write tool on a second source that pauses for approval |
| [mysql/mysql-support](mysql/mysql-support) | MySQL `support` | An inline source, whose connection settings sit in the manifest, and six SQL tools of its own |
| [sqlite/sqlite-inventory](sqlite/sqlite-inventory) | SQLite file `inventory.db` | A SQLite source with the prebuilt `execute_sql` left off |
| [multi-database/shop-overview](multi-database/shop-overview) | Postgres `shop` and MySQL `support` | One agent with sources of two types, whose answers combine both databases |
| [teams/shop-team](teams/shop-team) | Through its members | A team whose leader delegates to `postgres-sales` and `mysql-support` |

`shop-overview` and `shop-team` answer the same kind of question in two ways. `shop-overview` is one agent that calls the tools of both databases itself, while in `shop-team` a leader hands each question to the agent that owns the database.

## Set up Ixora

Skip this section if you already have an Ixora instance and the `ixora` CLI signed in to it.

Paste this prompt into a coding agent. It installs the CLI and starts an instance on your machine with Docker or Podman.

```text
Set up Ixora on this machine. Download
https://github.com/ixora-ai/ixora/releases/latest/download/setup.md
with curl, read the whole file, and follow it exactly.
```

Then configure a model provider, such as Anthropic:

```bash
ixora models providers add anthropic
```

The [models guide](https://ixora-docs.mintlify.app/guides/setup/models) lists the other providers.

To install Ixora by hand, follow the [installation guide](https://ixora-docs.mintlify.app/home/installation). To run it somewhere other than your own machine, see [Deploy Ixora](https://ixora-docs.mintlify.app/guides/deploy/overview).

## Before you begin

Clone this repository and run every command below from its root:

```bash
git clone https://github.com/ixora-ai/cookbook.git
cd cookbook
```

## Start the demo databases

`compose.yaml` starts the two demo databases, Postgres `shop` and MySQL `support`, and loads their data from `seed/` on the first start. Both containers join the network of your Ixora instance, so the instance reaches them as `cookbook-pg:5432` and `cookbook-mysql:3306`:

```bash
docker compose up -d
```

The release compose file of Ixora names its network `ixora_default`. If your instance runs on another network, set `IXORA_NETWORK` to its name before you start the databases (`docker network ls` lists the networks). With Podman, use `podman compose`.

The seed scripts create these logins. The passwords are throwaway demo values that you can override in your shell or in a `.env` file next to `compose.yaml`.

| Database | Login | Password | What it can do |
|---|---|---|---|
| Postgres `shop` | `shop` | `shop-owner-pass` | Owns the tables |
| Postgres `shop` | `shop_ro` | `shop-ro-pass` | Read the tables and the statistics views |
| Postgres `shop` | `shop_member` | `shop-member-pass` | Read the tables |
| MySQL `support` | `support_ro` | `support-ro-pass` | Read the tables, the process list and `performance_schema` |
| MySQL `support` | `support_member` | `support-member-pass` | Read the tables |

## Run postgres-sales

The agent's `shop` source runs on a stored connection named `shop_ro`, and its write tool `flag_order` runs on a second source, `shop_rw`. Store both connections, then apply and run the agent:

```bash
ixora connections add shop_ro --type postgres \
  --database-url postgres://shop_ro@cookbook-pg:5432/shop
ixora connections add shop_rw --type postgres --access read_write \
  --database-url postgres://shop@cookbook-pg:5432/shop
ixora agents apply postgres/postgres-sales
ixora agents run postgres-sales 'Who are our top 3 customers by revenue?'
```

Each `connections add` asks for the login's password. The connections are personal, so `apply` asks you to confirm that the agent may use them for everyone who runs it. An admin can add `--scope instance` to share a connection instead. `flag_order` pauses for approval before it writes.

## Run mysql-support

The agent's source is inline, so `apply` reads the password from the variable the manifest names and stores it in the instance's vault:

```bash
export SUPPORT_RO_PASSWORD=support-ro-pass
ixora agents apply mysql/mysql-support
ixora agents run mysql-support 'How many tickets are open or pending, by priority?'
```

## Run sqlite-inventory

Only an admin may add a SQLite connection or apply an agent with a SQLite source, because a SQLite file has no login. Build the file, copy it into the API container, and store the connection:

```bash
python3 seed/make_sqlite.py
docker cp data/inventory.db ixora-api-1:/data/inventory.db
ixora connections add inventory --scope instance --type sqlite \
  --database /data/inventory.db
ixora agents apply sqlite/sqlite-inventory
ixora agents run sqlite-inventory 'Which items are below their reorder point in WH-DEN?'
```

`ixora-api-1` is the API container of the release compose file. `docker ps` shows the name if yours differs.

## Run shop-overview and shop-team

`shop-overview` uses the `shop_ro` connection and the same inline MySQL source as `mysql-support`:

```bash
export SUPPORT_RO_PASSWORD=support-ro-pass
ixora agents apply multi-database/shop-overview
ixora agents run shop-overview 'For each country, show sales revenue next to the number of waiting support tickets.'
```

A team names its members by id and pins the version of each one, so apply `postgres-sales` and `mysql-support` before the team:

```bash
ixora teams apply teams/shop-team
ixora teams run shop-team 'Which customers spent the most, and do any of them have open tickets?'
```

## Use your own databases

Each example runs on any Postgres or MySQL server that holds the demo data. Run the files in `seed/postgres` or `seed/mysql` on your server in file order, or create the logins yourself before you load the SQL files. Then store a connection to your server under the name a source uses, or under any name and map it when you apply:

```bash
ixora agents apply postgres/postgres-sales --connection shop=<your-connection>
```

For an inline source, change `host`, `port` and `user` in the agent's `agent.md` before you apply it.

## Learn more

- [The agent manifest](https://ixora-docs.mintlify.app/guides/manifests/agent) explains each section of `agent.md`.
- [Connect an agent to a database](https://ixora-docs.mintlify.app/guides/build/connect-database) covers connections, access and inline sources.
- [Write SQL tools](https://ixora-docs.mintlify.app/guides/build/write-tools) covers the `tools` section.

## License

Apache-2.0. See [LICENSE](LICENSE).
