# POSTGRESQL

A beginner-friendly PostgreSQL guide covering introduction, installation across operating systems (Windows, macOS/Homebrew, Linux, Docker), initial setup, and basic commands.

## Table of Contents

1. [Introduction](#introduction)
2. [Installation and Setup](#installation-and-setup)
    - [Windows](#windows)
    - [macOS](#macos)
    - [Linux](#linux)
    - [Docker](#docker)
    - [Service Management](#service-management)
    - [Initial Setup and Verification](#initial-setup-and-verification)
3. [Connecting with psql](#connecting-with-psql)
4. [Basic Commands](#basic-commands)
    - [psql Meta-Commands](#psql-meta-commands)
    - [Terminal CLI Commands](#terminal-cli-commands)
    - [Backup and Restore](#backup-and-restore)
5. [Cheatsheet](#cheatsheet)

## Introduction

PostgreSQL (often called Postgres) is a free, open-source relational database management system (RDBMS) used to store, organize, and manage structured data. It is known for being reliable, secure, and widely used with backend frameworks like Django, Node.js, Spring Boot, and Rails.

Basic terms to know:

| Term | Description |
|:---|:---|
| Database | A container that holds your project's tables and data. |
| Table | A collection of related data organized into rows and columns. |
| User / Role | An account used to log in and manage databases. |
| `psql` | The built-in command-line tool for interacting with PostgreSQL. |
| pgAdmin | An optional graphical (GUI) app for managing PostgreSQL visually. |
| Port `5432` | The default network port PostgreSQL runs on. |

## Installation and Setup

### Windows

#### Official Graphical Installer (Recommended)

1. Download the installer from [postgresql.org/download/windows](https://www.postgresql.org/download/windows/).
2. Run the installer and keep the default components selected (**PostgreSQL Server**, **pgAdmin 4**, and **Command Line Tools**).
3. Choose a password for the default `postgres` superuser account and keep the default port (`5432`).
4. If `psql` is not recognized in PowerShell, add PostgreSQL's `bin` folder to your system `PATH` (for example, `C:\Program Files\PostgreSQL\17\bin`).

#### Winget

```powershell
winget install PostgreSQL.PostgreSQL.17
```

#### Chocolatey

```powershell
choco install postgresql
```

#### Scoop

```powershell
scoop install postgresql
```

Verify installation in PowerShell:

```powershell
psql --version
```

### macOS

#### Homebrew (Recommended)

Install PostgreSQL:

```bash
brew install postgresql@17
```

Add `psql` to your `PATH` (Apple Silicon uses `/opt/homebrew`; Intel Macs use `/usr/local`):

```bash
echo 'export PATH="/opt/homebrew/opt/postgresql@17/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Start PostgreSQL as a background service:

```bash
brew services start postgresql@17
```

Verify installation:

```bash
psql --version
```

#### Postgres.app

1. Download from [postgresapp.com](https://postgresapp.com/) and move it to `/Applications`.
2. Open the app and click **Initialize**.
3. Add the CLI tools to your `PATH`:

```bash
sudo mkdir -p /etc/paths.d && echo /Applications/Postgres.app/Contents/Versions/latest/bin | sudo tee /etc/paths.d/postgresapp
```

### Linux

#### Ubuntu / Debian

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

#### Fedora / RHEL / Rocky / AlmaLinux

```bash
sudo dnf install -y postgresql-server postgresql-contrib
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

#### Arch Linux / Manjaro

```bash
sudo pacman -S postgresql
sudo -iu postgres initdb -D /var/lib/postgres/data
sudo systemctl enable --now postgresql
```

#### openSUSE

```bash
sudo zypper install postgresql-server postgresql-contrib
sudo systemctl enable --now postgresql
```

#### Alpine Linux

```bash
apk add postgresql postgresql-contrib
rc-service postgresql setup
rc-service postgresql start
```

### Docker

Run PostgreSQL inside a container without installing it locally:

```bash
docker run -d \
  --name my-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:17
```

Connect to the container with `psql`:

```bash
docker exec -it my-postgres psql -U postgres -d mydb
```

### Service Management

| Platform | Start | Stop | Restart | Status |
|:---|:---|:---|:---|:---|
| Linux (`systemd`) | `sudo systemctl start postgresql` | `sudo systemctl stop postgresql` | `sudo systemctl restart postgresql` | `sudo systemctl status postgresql` |
| macOS (Homebrew) | `brew services start postgresql@17` | `brew services stop postgresql@17` | `brew services restart postgresql@17` | `brew services list` |
| Windows (PowerShell) | `Start-Service postgresql-x64-17` | `Stop-Service postgresql-x64-17` | `Restart-Service postgresql-x64-17` | `Get-Service postgresql*` |

### Initial Setup and Verification

1. **Open `psql`:**

On Linux:

```bash
sudo -i -u postgres
psql
```

On Windows (PowerShell):

```powershell
psql -U postgres
```

On macOS (Homebrew):

```bash
psql postgres
```

2. **Set or change the `postgres` password inside `psql`:**

```text
\password postgres
```

3. **Check your active connection info:**

```text
\conninfo
```

4. **Exit `psql`:**

```text
\q
```

5. **Standard connection URL (used in `.env` files for apps like Django or Node.js):**

```text
postgresql://username:password@localhost:5432/database_name
```

## Connecting with psql

| Command | Description |
|:---|:---|
| `psql -U postgres` | Connects to PostgreSQL as the default `postgres` user. |
| `psql -U postgres -d mydb` | Connects directly to a specific database (`mydb`). |
| `psql -h localhost -p 5432 -U postgres -d mydb` | Connects by specifying host, port, user, and database. |
| `psql "postgresql://user:pass@localhost:5432/mydb"` | Connects using a connection URL. |
| `psql -U postgres -d mydb -f file.sql` | Runs commands saved inside a `.sql` file. |

## Basic Commands

### psql Meta-Commands

These commands are typed inside the `psql` prompt and always start with a backslash (`\`).

| Command | Description |
|:---|:---|
| `\l` | Lists all databases. |
| `\c mydb` | Connects (switches) to the database named `mydb`. |
| `\dt` | Lists all tables in the current database. |
| `\d table_name` | Shows the columns and details of a specific table. |
| `\du` | Lists all users and roles. |
| `\dn` | Lists all schemas. |
| `\password` | Changes the password of the current user. |
| `\conninfo` | Shows current database, user, host, and port info. |
| `\x` | Toggles expanded display (helpful when tables are too wide). |
| `\i file.sql` | Runs a `.sql` file from inside `psql`. |
| `\! clear` | Clears the terminal screen (use `\! cls` on Windows). |
| `\?` | Shows help for all `psql` commands. |
| `\q` | Quits `psql`. |

### Terminal CLI Commands

These commands are run in your normal terminal (PowerShell, Bash, or Zsh), outside of `psql`.

| Command | Description |
|:---|:---|
| `psql --version` | Checks the installed PostgreSQL client version. |
| `pg_isready` | Checks if the PostgreSQL server is running and ready. |
| `createdb -U postgres mydb` | Creates a new database named `mydb`. |
| `dropdb -U postgres mydb` | Deletes the database named `mydb`. |
| `createuser -U postgres --interactive` | Creates a new PostgreSQL user step-by-step. |
| `dropuser -U postgres username` | Deletes a PostgreSQL user. |

### Backup and Restore

| Command | Description |
|:---|:---|
| `pg_dump -U postgres mydb > backup.sql` | Exports `mydb` into a plain SQL backup file. |
| `psql -U postgres -d mydb -f backup.sql` | Restores a plain SQL backup file into `mydb`. |
| `pg_dump -U postgres -Fc mydb -f backup.dump` | Exports `mydb` into a compressed backup file. |
| `pg_restore -U postgres -d mydb backup.dump` | Restores a compressed backup file into `mydb`. |

## Cheatsheet

| Command | Description |
|:---|:---|
| `psql --version` | Check installed version. |
| `pg_isready` | Check if PostgreSQL server is running. |
| `psql -U postgres` | Open `psql` as `postgres`. |
| `psql -U postgres -d mydb` | Open `psql` connected to `mydb`. |
| `createdb -U postgres mydb` | Create a new database. |
| `dropdb -U postgres mydb` | Delete a database. |
| `\l` | List all databases (inside `psql`). |
| `\c mydb` | Switch to `mydb` (inside `psql`). |
| `\dt` | List all tables (inside `psql`). |
| `\d table_name` | Inspect a table's structure (inside `psql`). |
| `\du` | List all users (inside `psql`). |
| `\q` | Exit `psql`. |
| `pg_dump -U postgres mydb > backup.sql` | Back up a database. |
| `psql -U postgres -d mydb -f backup.sql` | Restore a database from backup. |
