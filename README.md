# Mini 1: Distributed Crawler

A Rust/Tokio crawler with a Redis-backed frontier and a command-line interface.
This repository contains a work-in-progress implementation; see

## Requirements

- Rust and Cargo (edition 2021).
- Docker with its engine running.
- Network access to the sites being crawled.

Run the following commands from the directory containing `Cargo.toml`. The
examples use PowerShell on Windows; the Cargo and Docker commands also work on
other platforms.

## Build and run

1. Start a dedicated Redis instance on the local machine:

   ```powershell
   docker run --name mini1-redis -d -p 127.0.0.1:6379:6379 redis:7
   docker exec mini1-redis redis-cli ping
   ```

   The ping should return `PONG`. If the container already exists, use
   `docker start mini1-redis` instead of creating it again. Port 6379 must be
   available.

2. Build the crawler:

   ```powershell
   cargo build
   ```

3. In a separate terminal, from the same directory, start a node:

   ```powershell
   cargo run -- node
   ```

   Start additional nodes by running the same command in separate terminals.
   Leave the nodes running while using the CLI and stop each with Ctrl+C.
   Each node allows at most 10 concurrent crawling tasks.

4. In another terminal, submit one or more jobs:

   ```powershell
   cargo run -- submit https://books.toscrape.com/ https://example.org/
   ```

   Each URL is a separate job. Copy the printed job ID for the commands below.
   Submitting the same raw URL again prints its existing ID.

5. Check progress, follow it, and request the statistics:

   ```powershell
   cargo run -- status <JOB_ID>
   cargo run -- status -f <JOB_ID>
   cargo run -- stats <JOB_ID>
   ```

   Replace `<JOB_ID>` with the printed ID (without angle brackets). `status -f`
   polls once per second and exits when it considers the job done. The current
   `stats` command can also print partial statistics; wait for completion and
   read the limitations below.

   Alternatively, with a node already running, submit one URL and immediately
   follow it using a PowerShell variable:

   ```powershell
   $submission = (cargo run -- submit https://books.toscrape.com/ | Out-String).Trim()
   if ($LASTEXITCODE -ne 0) { throw "Submission failed" }
   $submission
   if ($submission -notmatch '(?m)^job ([0-9a-f]{8})\s') { throw "Could not find job ID" }
   $jobId = $Matches[1]
   cargo run -- status -f $jobId
   cargo run -- stats $jobId
   ```

   A previously submitted URL reuses its existing job, so following a completed
   job will exit immediately. A small job may also finish before the first
   status update.

   To see all command options:

   ```powershell
   cargo run -- --help
   cargo run -- status --help
   ```

All commands currently connect to `redis://127.0.0.1:6379`; there is no Redis
address option yet. Consequently, the current binary cannot point nodes on
other machines at a shared Redis server without a code change.

To clear jobs for a fresh test, only when this is a dedicated Redis instance:

```powershell
cargo run -- clean
```

**Warning:** `clean` executes Redis `FLUSHALL`, deleting every key in every
database on that Redis server, including unrelated data. Stopping a container
does not necessarily clear its data. Stop the dedicated container when finished:

```powershell
docker stop mini1-redis
```

## Tests

Run the existing unit tests:

```powershell
cargo test
```

They exercise the parser's link resolution, fragment removal, path filtering,
word counting, and extension handling. They do not prove distributed
coordination or end-to-end correctness.

For a manual integration check, start Redis and one node as above, submit a
small site, follow its job, and request its stats. Repeat with multiple nodes.
Try submitting the same URL twice and submitting two URLs together. For a
single-node versus multi-node comparison, record the first result, clear only
the dedicated Redis instance with `cargo run -- clean`, change the number of
nodes, and submit the same URL again. Compare file, extension, and word counts;
use an unchanged test site, since a changing live site can produce different
results. The current implementation has known races, so these checks may expose
incorrect or inconsistent results rather than pass.

## How it currently works

- `submit` hashes the raw input URL into a job ID and stores the parsed base URL
  in `job:<id>:meta`, the starting URL in `job:<id>:frontier`, and the URL in
  `job:<id>:visited`. Jobs use separate keys.
- Nodes poll job metadata, pop URLs from each Redis frontier, increment an
  in-flight counter, and launch Tokio tasks. Each task fetches its URL with
  HTTP GET and updates a stats hash for successful responses.
- HTML responses are parsed for anchor `href` links and text. Discovered links
  are resolved relative to the page, have fragments removed, and are checked
  against the base. An atomic Redis `SADD` decides whether a link is new before
  it is pushed onto the frontier.
- `status` estimates crawled URLs as visited minus frontier and in-flight
  counts. It reports done when the frontier and in-flight counts are both zero.
  Statistics are stored in Redis and remain there until cleared or lost with
  the Redis instance.

### URL and counting choices

The current base check compares domains and uses a string prefix on the URL
path; it does not compare scheme or port or enforce a path-segment boundary.
Queries remain part of discovered URLs; fragments are removed from discovered
links, but not normalized on the initially submitted URL. Redirects are followed
by the HTTP client without a base-path check. Only anchor links are extracted.

Successful responses whose content type contains `text/html` are counted as
`html`, regardless of their URL extension. Other extensions are taken from the
last dot in the URL path and lowercased; paths without an extension use `html`.
HTML text is split on whitespace, and tokens whose lowercased first character
is ASCII `a` through `z` are counted. The parser excludes tags, attributes and
comments, but may include text from script and style elements.

## Current limitations and implementation work

This is not yet a complete implementation of the assignment:

- Claiming a URL and incrementing the in-flight counter are separate Redis
  operations. `status` can therefore report done while a node is claiming
  work. Make claiming and completion accounting atomic, and ensure discovered
  work is enqueued before the current work is marked complete.
- `stats` does not check completion and can show partial results. A job with no
  successful responses may have no stats hash at all. Persist and return final
  zero-valued statistics as well, and reject stats requests while running.
- The raw URL is hashed into a 32-bit job ID, which can collide. Submission
  checks and initialization are not atomic, so concurrent submissions can
  interfere. Normalize job identity, avoid collisions, and atomically create
  or look up a job.
- Tighten URL scope and redirect handling so requests cannot escape the base
  path. Normalize the submitted URL consistently with discovered links.
- Requests currently use GET for every URL rather than HEAD for non-HTML files,
  and HTML responses are classified as `html` even if their URL has a different
  extension. Align extension counting and file retrieval with the assignment.
- Several Redis and HTTP failures are ignored. Surface errors and make the
  updates to visited, frontier, progress, and stats consistent. Add integration
  tests for concurrent nodes, overlapping links, broken links, empty results,
  job completion, and equivalent results with different node counts.
- Add a configurable Redis address to the CLI and nodes to support machines
  sharing one Redis instance. Node crash recovery is not implemented.

See the assignment hand-in instructions for repository visibility, tagging
`1.0.0`, and submission.
