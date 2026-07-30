# Upgrading from before v0.5.0 (Linux)

**Applies to:** upgrading to **v0.5.0 or later** from a version **before v0.5.0**, on Linux. If you first installed **v0.5.0 or later**, this page doesn't apply — there's nothing to migrate; just update normally (see [Installing on Linux](Installing-on-Linux)).

Starting with **v0.5.0**, LPDO runs the database as an always-on **system service** (`lpdo-server`) under a dedicated `lpdo` user, which keeps the database at:

```
/var/lib/lpdo/.chess-db/chess.db
```

Versions **before v0.5.0** kept it in your home profile:

```
~/.chess-db/chess.db
```

Because the location changed, upgrading from a pre-v0.5.0 version means you **copy your database across once**. If you don't, v0.5.0 starts with a fresh, empty database at the new location and **your existing games won't appear**.

> ### Your data is not lost
> The upgrade never touches your old database — it stays exactly where it was, at `~/.chess-db/chess.db`. So if you've **already upgraded** and your games are missing, nothing is gone: just run the steps below to bring the old database over. They work equally well before or after upgrading.
>
> The database is a single file (`chess.db`) holding all of your games, players and collections.

## 1. Install LPDO

Install as described in **[Installing on Linux](Installing-on-Linux)**. The APT repository is the easiest route, and from **v0.13.1** it removes the old pre-0.5.0 `lpdo` package for you automatically — so there's no manual purge and no `/usr/bin/chess-db` file-conflict error.

Then continue below to bring your database over.

> Already upgraded and just recovering your games? Continue from **step 2**.

## 2. Stop the server

The database must not be open while you copy it:

```bash
sudo systemctl stop lpdo-server
```

Also close the LPDO desktop app if it is running.

## 3. Copy your database to the server's location

```bash
# Create the server's data directory.
sudo mkdir -p /var/lib/lpdo/.chess-db

# Copy your existing database across.
sudo cp ~/.chess-db/chess.db /var/lib/lpdo/.chess-db/chess.db

# If a write-ahead log is present, copy it too.
[ -f ~/.chess-db/chess.db.wal ] && sudo cp ~/.chess-db/chess.db.wal /var/lib/lpdo/.chess-db/

# Hand ownership to the lpdo service user — required, or the server can't read it.
sudo chown -R lpdo:lpdo /var/lib/lpdo/.chess-db
```

`~/.chess-db` expands to **your** home directory. If your database lived somewhere else, adjust the source path accordingly.

## 4. Start the server

```bash
sudo systemctl start lpdo-server
```

## 5. Verify

```bash
systemctl status lpdo-server           # should be "active (running)"
curl -s http://localhost:7777/status   # shows the game/player counts from your database
```

Or just open the LPDO app — your games should be there.

---

### Notes

- **Bring cached downloads too (optional).** Your games all live in `chess.db`, so copying that one file is enough. To also carry over cached source downloads (TWIC archives, etc.), copy the whole directory instead of the single file:
  ```bash
  sudo cp -a ~/.chess-db/. /var/lib/lpdo/.chess-db/
  sudo chown -R lpdo:lpdo /var/lib/lpdo/.chess-db
  ```
- **Custom data location.** If you run the server with `LPDO_DATA_DIR` set, its database is at `$LPDO_DATA_DIR/.chess-db/chess.db` instead — copy there, and match that directory's ownership.
- **Confirm the source path.** Unsure where your old database is? The app's *Maintenance* panel shows it, or the running server reports it at `http://localhost:7777/status` (the `db_path` field).
