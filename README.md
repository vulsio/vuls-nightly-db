# vuls-nightly-db

Lock files for the vuls DBs published to `ghcr.io/vulsio/vuls-nightly-db`.

A lock is the recipe of one published DB: every data source in the DB, in
the order it is added, and where its data comes from. A source has a `type`
and an object of that type. The only type is `dotgit`: the OCI repository of
the source's extracted dotgit (the `.git` of the extracted repository,
without a worktree, pushed as an OCI image), the extracted branch, and the
commit on that branch the DB is built from.

| Lock | DB | Built by |
| --- | --- | --- |
| `db-nightly.lock.json` | `:nightly` | `db-nightly.yml` in [vulsio/vuls-data-db](https://github.com/vulsio/vuls-data-db) |

```json
{
  "sources": [
    {
      "name": "alma-errata",
      "type": "dotgit",
      "dotgit": {
        "repository": "ghcr.io/vulsio/vuls-data-db:vuls-data-extracted-alma-errata",
        "branch": "nightly",
        "commit": "<40 hex>"
      }
    }
  ]
}
```

Each source names its own `branch`, so one DB can take a source from `main`
and the others from `nightly`. A dotgit may also carry `"hold": true`, next
to its commit: it tells the guard to leave that commit where it is (see
below). The build does not read it.

In `db-nightly.lock.json` every source is a dotgit with a commit.
`db-nightly.yml` builds no other lock, so that nothing gets into the DB
without passing the guard or an approve.

The same DB can be rebuilt anywhere from a lock at any commit of this
repository, as long as every source's commit is still in its dotgit. The
dotgit that `repository` names moves with every extract and keeps its
history, so the `commit` is what pins the data; once that history has been
truncated past a commit, the build stops with an error naming it instead of
building something else:

```sh
vuls db build db-nightly.lock.json --dbpath ./vuls.db
```

## Who changes a lock

- **The per-source guard** in vuls-data-db, after each extract: when the
  source's change passes the diff guard, it moves that source's `commit` to
  the extracted head. It changes nothing else, and it leaves a held source
  alone. For now it runs after extracts of the `nightly` branch only, so a
  source on another branch is moved only by `approve.yml`.
- **`approve.yml`** in vuls-data-db, run by hand: sets a source's `commit`
  (e.g. after a guard failed on a change judged correct, or to roll a source
  back). Run with `hold`, it also writes `"hold": true`, so that the guard
  does not move the source forward again at its next extract; a later run
  without `hold` removes it.
- **Pull requests here**: adding or removing a source, reordering, or
  changing a source's `repository` or `branch`. A source added here also
  needs an entry in `db-guard.json` in vuls-data-db. Review a new or changed
  `repository` closely: the build pulls whatever dotgit it names and checks
  it out (its `.git/config` applies), and nothing but such a pull request
  can change it, since the guard and `approve.yml` set only `commit` and
  `hold`.
  Check the file before opening the PR by building a db of the added source
  alone (the lock is validated before anything is pulled):

  ```sh
  jq '.sources |= map(select(.name == "<name>"))' db-nightly.lock.json | vuls db build - --dbpath ./check.db
  ```

Every commit records who or which run moved what. This repository has no
workflows of its own.
