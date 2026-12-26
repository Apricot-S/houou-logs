# houou-logs

Tools to download Houou (Phoenix) logs from tenhou.net

> [!CAUTION]
> Tenhou prohibits redistribution of game logs. Do not publish, share, mirror, or redistribute downloaded log data.
>
> References:
>
> - <https://tenhou.net/sc/raw/>
> - <https://x.com/tsuno_s/status/2052271028982931548>

<!-- -->

> [!WARNING]
> Tenhou allows only **one session** to download logs at a time.
> Running multiple instances (e.g., via multiple terminals or background processes) **violates Tenhou's terms of use** and may result in access restrictions or bans.
>
> This tool is designed to operate with a **single session only**, in accordance with Tenhou's policy.
> While it does not prevent concurrent execution at the system level, **do not attempt to run multiple sessions simultaneously.**
>
> References:
>
> - <https://tenhou.net/sc/raw/>
> - <https://x.com/tsuno_s/status/1804487739657580636>

## Implementation concept diagram

![implementation-concept-diagram](docs/implementation-concept-diagram.svg)

## Installation

```sh
# With pip.
houou-logs$ pip install .
# With uv.
houou-logs$ uv tool install .
```

## Usage

Use `import`, `fetch`, or `yakuman` to add log IDs to a SQLite database.
Then run `download` with the same database path to retrieve the logs.
You can check the downloaded XML with `validate` or save it to files with `export`.

> [!NOTE]
> The first command you run on a database created with houou-logs **2.1.2 or earlier** adds any missing indexes automatically.
> Existing indexes and logs are preserved. No reimport is needed.
>
> Creating indexes requires additional disk space and may take some time.

### Import log IDs from a yearly archive

Use `import` if you already have a yearly ZIP archive of Houou (Phoenix) log IDs.

```sh
houou-logs import <db-path> <archive-path>
```

**Example** — Import the 2009 archive from the current directory.

```sh
houou-logs import db/2009.db scraw2009.zip
```

> [!NOTE]
> Houou games are available from 2009 onward.
> The yearly archive URL (`https://tenhou.net/sc/raw/scrawYYYY.zip`) currently returns HTTP 404.

#### Rerunning an import

The command saves each list file only after reading and inserting all its entries.
You can rerun the same archive safely. Existing IDs are ignored.
Importing IDs does not update the FileIndex used by `fetch`.

| Condition                   | What happens                                                                        |
| --------------------------- | ----------------------------------------------------------------------------------- |
| Invalid log ID              | The command reports the ID, skips it, and continues.                                |
| A list file fails to import | The command rolls back changes for that file and stops. Earlier files remain saved. |

### Fetch latest log IDs

Use `fetch` to add recent log IDs from Tenhou.
The command compares file sizes in Tenhou's FileIndex to skip unchanged list files.

```sh
houou-logs fetch <db-path> [--archive]
```

| Mode        | Date range                                | Example                                         |
| ----------- | ----------------------------------------- | ----------------------------------------------- |
| Default     | Latest 7 days                             | `houou-logs fetch db/current-year.db`           |
| `--archive` | January 1 of this year through 7 days ago | `houou-logs fetch db/current-year.db --archive` |

#### Update interval

Wait **20 minutes** between FileIndex requests in the same mode.
Each mode tracks its own attempts, including failed requests.
If you run the same mode too soon, the command exits successfully without requesting the FileIndex.

#### List file errors

| Condition                                                | What happens                                                         |
| -------------------------------------------------------- | -------------------------------------------------------------------- |
| HTTP 408, 429, 5xx, or a network error                   | The command counts the file as failed and stops without retrying.    |
| Other HTTP errors (such as 404) or invalid file contents | The command reports the failed file and continues with the next one. |

Successful imports remain saved. Run `fetch` again after the update interval to retry failed and pending files.
If Tenhou sends `Retry-After`, use the displayed delay in seconds or HTTP date to plan your next attempt.

#### Fetch summary

- **Inserted IDs** — New IDs saved to the database.
- **Files fetched** — List files imported successfully.
- **Files failed** — List files that failed during retrieval or import.

Neither file count includes unprocessed files.

### Fetch yakuman log IDs

Use `yakuman` to find games with a yakuman in a given month.

```sh
houou-logs yakuman <db-path> <year> <month>
```

**Example** — Fetch IDs for January 2007.

```sh
houou-logs yakuman db/yakuman.db 2007 01
```

#### Coverage

- Records start in October 2006.
- The search covers all four-player tables, including Houou (Phoenix).
- Three-player games are excluded.

### Download log contents

Use `download` to store mjlog data for IDs already in the database.
The command processes only matching IDs that are still marked as undownloaded.

```sh
houou-logs download <db-path> [--players <PLAYERS>] [--length <LENGTH>] [--limit <LIMIT>]
```

**Example** — Process up to 50 three-player hanchan logs.

```sh
houou-logs download db/2024.db --players 3 --length h --limit 50
```

#### Download options

| Option            | Values                                                   | Default                        |
| ----------------- | -------------------------------------------------------- | ------------------------------ |
| `-p`, `--players` | `4` or `3` players                                       | Both                           |
| `-l`, `--length`  | `t` for tonpu (East only) or `h` for hanchan (two winds) | Both                           |
| `--limit`         | Maximum number of logs to process, including failures    | All matching undownloaded logs |

#### Download errors

| Condition                                                                    | What happens                                                                                                             |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| HTTP 408, 429, 5xx, or a network error                                       | The command stops without retrying. The affected ID and remaining IDs stay unprocessed.                                  |
| Other HTTP errors (such as 404), missing log content, or compression failure | The command marks the ID as processed with an error and continues. Later runs skip it until it is reset to undownloaded. |

After a temporary error, run `download` again to resume. Previously saved logs are preserved.
If Tenhou sends `Retry-After`, wait for the displayed number of seconds or until the displayed HTTP date.

#### Download summary

- **Processed** — Successful downloads plus failures.
- **Downloaded** — Logs saved successfully.
- **Failed** — Permanent retrieval errors and compression failures.

An ID that triggers a temporary stop is excluded from all three counts.

### Validate downloaded logs

Use `validate` to check whether each downloaded mjlog file can be parsed as XML.
The command skips pending IDs.

```sh
houou-logs validate <db-path>
```

**Example** — Check the logs in the 2024 database.

```sh
houou-logs validate db/2024.db
```

#### Validation errors

| Condition                   | What happens                                                                                          |
| --------------------------- | ----------------------------------------------------------------------------------------------------- |
| Invalid or unreadable log   | The command resets the ID to undownloaded. Run `download` again to retrieve it.                       |
| Interruption or I/O failure | Resets from completed batches remain saved. The current batch and unchecked entries remain unchanged. |

The command saves resets after each batch of up to **1,000 entries**.

> [!NOTE]
> Some logs contain malformed XML at the source.
> For example, [#43](https://github.com/Apricot-S/houou-logs/issues/43) reports duplicate `owari` attributes on a `RYUUKYOKU` element.

#### Validation summary

- **Checked** — Downloaded logs examined.
- **Valid** — Logs that parsed successfully.
- **Reset** — Invalid or unreadable logs marked for download again.
- **Total IDs** — All IDs in the database, including pending ones.

### Export downloaded logs as XML

Use `export` to write one `.xml` file per matching log to the output directory.
**Existing files with the same names are overwritten.**

```sh
houou-logs export <db-path> <output-dir> [--players <PLAYERS>] [--length <LENGTH>] [--limit <LIMIT>] [--offset <OFFSET>]
```

**Example** — Skip the first 50 four-player tonpu logs and export up to 100 more.

```sh
houou-logs export db/2024.db xml/2024/4p/tonpu --players 4 --length t --limit 100 --offset 50
```

#### Export options

| Option            | Values                                                      | Default           |
| ----------------- | ----------------------------------------------------------- | ----------------- |
| `-p`, `--players` | `4` or `3` players                                          | Both              |
| `-l`, `--length`  | `t` for tonpu (East only) or `h` for hanchan (two winds)    | Both              |
| `--limit`         | Maximum number of logs to export                            | All matching logs |
| `--offset`        | Number of matching logs to skip. Ignored without `--limit`. | `0`               |

#### Export errors

| Condition                      | What happens                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Corrupt or truncated gzip data | The command reports the log ID, skips the log, and continues. The exported count excludes skipped logs. |

### Exit codes

| Code  | Meaning                                                                                                                                    |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `0`   | Success, including runs with nothing to process. Skipped IDs during import and skipped corrupt logs during export do not change this code. |
| `1`   | I/O or response parsing error. Also returned if any list file or download fails, even after partial success or a temporary stop.           |
| `2`   | Invalid arguments or input.                                                                                                                |
| `3`   | `validate` completed and reset at least one invalid or unreadable log.                                                                     |
| `130` | Interrupted by the user.                                                                                                                   |

The following cases also count as success when no errors occur.

- `fetch` skips a request within the 20-minute interval, finds no changes, or receives a valid empty index or list.
- `fetch` finds only IDs already in the database.
- `download` finds no matching IDs.
- `validate` finds no logs to check.

## Acknowledgments

This project is heavily inspired by:

- [phoenix-logs](https://github.com/MahjongRepository/phoenix-logs), created by [Aleksei Lisikhin](https://github.com/Nihisil).

## License

Copyright (c) Apricot S. All rights reserved.

Licensed under the [MIT license](LICENSE).
