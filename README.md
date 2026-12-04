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
| `db-0.lock.json` | `:0` and `:latest` | `db-main.yml` in [vulsio/vuls-data-db](https://github.com/vulsio/vuls-data-db) |
| `db-nightly.lock.json` | `:nightly` | `db-nightly.yml` in vulsio/vuls-data-db |

A lock is named after its DB: `0` is the schema version the main DB is
published under, so a DB of a new schema gets a lock of its own.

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

Each source names its own `branch`: `db-0.lock.json` reads `main` and
`db-nightly.lock.json` reads `nightly`, and one DB can take a source from
the other branch for a while. A dotgit may also carry `"hold": true`, next
to its commit: it tells the guard to leave that commit where it is (see
below). The build does not read it.

In both locks every source is a dotgit with a commit, and each workflow
builds its own lock only. It builds what the lock says and
judges nothing itself: what checks a commit is the way it got into the lock,
one of the three below.

The same DB can be rebuilt anywhere from a lock at any commit of this
repository, as long as every source's commit is still on its `branch` in its
dotgit. The dotgit that `repository` names moves with every extract and
keeps its history, so the `commit` is what pins the data. Once the branch no
longer reaches a commit (its history was truncated past it, or the branch
was rewound), the build stops with an error naming it instead of building
something else:

```sh
vuls db build db-0.lock.json --dbpath ./vuls.db
```

## Who changes a lock

- **The per-source guard** in vuls-data-db, after each extract: when the
  source's change passes, it moves that source's `commit` to the extracted
  head. Passing means that the source builds at the new commit and that the
  diff guard accepts the change from the old one. Sources that
  `db-guard.json` marks `"diff": false` (no detection data: KEV lists,
  exploits, CWE and the like) are built but not diffed, so for them a moved
  commit says only that the new data builds. The guard judges only a head
  that descends from the lock's commit: when that commit is gone from the
  branch (truncated away) or the branch was rewound, the guard fails, for
  any source, and the commit is set by hand with `approve.yml`. The guard
  changes nothing else, and it leaves a held source alone. It runs after the
  extracts of both branches, and the extract of a branch judges the sources
  of every lock that name that branch.
- **`approve.yml`** in vuls-data-db, run by hand: moves a source's `commit`
  `from` the commit it is at `to` another (e.g. after a guard failed on a
  change judged correct, or to roll a source back). Both are given, and it
  writes only while the source is still at `from`; `from` is only compared
  with the lock, so it may be a commit the dotgit no longer has. Of `to` it
  checks that it is a commit on the source's branch, and no more: it does
  not build or diff the source before writing, and then starts the DB
  build. The judgment is the operator's, and a commit that `vuls db build`
  cannot add stops the build for every source. Run with `hold`, it also
  writes `"hold": true`, so that the guard does not move the source forward
  again at its next extract. Every run sets the hold as asked, so a run
  without `hold` releases it. To hold or release a source where it is, give
  its current commit as both `from` and `to`.
- **Pull requests here**: adding or removing a source, reordering, or
  changing a source's `repository` or `branch`. A source added here also
  needs an entry in `db-guard.json` in vuls-data-db. Review a new or changed
  `repository` closely: the build pulls whatever dotgit it names and checks
  it out (its `.git/config` applies), and nothing but such a pull request
  can change it, since the guard and `approve.yml` set only `commit` and
  `hold`. A commit set here is built without the guard or `approve.yml`
  having seen it, so the review of the pull request is its only check.
  Check the file before opening the PR. Build a db of the added source
  alone (the lock is validated before anything is pulled), and, since that
  looks at one source only, check that no name or repository is used twice:
  the build refuses the whole lock if one is.

  ```sh
  jq '.sources |= map(select(.name == "<name>"))' db-<db>.lock.json | vuls db build - --dbpath ./check.db
  jq -e '([.sources[].name] | length == (unique | length)) and ([.sources[].dotgit.repository] | length == (unique | length))' db-<db>.lock.json
  ```

Every commit records who or which run moved what. This repository has no
workflows of its own.
