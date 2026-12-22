# mezun

SQL migration ordering checker: mezun verifies that database migration files form a clean, repeatable sequence before anyone applies them.

## Merge accidents

Two developers each add migration number 0042 on separate branches, both pass review and the merge is clean because the filenames differ. The database that already ran one of them never runs the other. Timestamps as prefixes reduce the chance but introduce ordering surprises of their own.

## Usage

```sh
mezun db/migrations
mezun --applied applied.txt db/migrations
mezun --base origin/main --strict db/migrations
```

The second form compares the folder with a list of versions already applied to an environment. The third looks at what a branch adds relative to its target.

## Checks

- Duplicate or skipped version numbers.
- A new migration that sorts before one already applied.
- Applied files whose checksum has since changed.
- Missing down scripts where the project convention requires them.
- Statements that cannot run inside a transaction mixed with ones that can.

## Risky statements

Some statements are valid and still dangerous on a busy table. Adding an index without the concurrent option blocks writes, adding a column with a volatile default rewrites the table and renaming a column breaks the application instances still running the old code. mezun reports these as warnings with the safer two step alternative.

## Dialect

Parsing is aimed at PostgreSQL and uses its own grammar library, so dollar quoted function bodies and comments are handled properly instead of being split on semicolons. MySQL and SQLite are supported for the ordering checks only.

## Never connects

No database connection is made and no credentials are needed. The applied list is a plain text file you can export from whatever bookkeeping table your migration runner keeps. This keeps the check cheap enough to run on every pull request.

## Waivers

A comment at the top of a file, `-- mezun: allow rewrite reason`, silences one warning for that migration. The reason is mandatory and appears in the report, so that the decision stays visible to the next reader.

## Renumbering

`mezun renumber` moves the files introduced by your branch to follow the newest one on the base, preserving their relative order, and updates references in a manifest if there is one. It refuses to touch any file that appears in the applied list.

## Exit status

The command exits with 0 if the sequence is sound, 1 for errors and 2 if only warnings were found under `--strict`.

## Naming

Files must start with digits followed by an underscore and a short description, and the pattern can be changed with `--name-pattern` for projects with a different convention. Stray files such as editor backups are listed so they are not picked up by a runner that loads everything in the folder.

## Seeds and data changes

Files that only move rows are held to a different standard from files that change structure. A large update without batching is flagged because it holds locks for as long as it runs and can fill the write ahead log.

## Baseline for old projects

`--since 0100` limits statement analysis to files numbered after that point, so years of history do not produce hundreds of warnings on the first day. Ordering checks still cover everything.
