# SQL MLOps Reference

**From a CPU reading to a reproducible experiment**

A scheduled job sends 48 measurements to SQL Server. The connection drops before the client sees the result. Someone runs the job again. A report now shows 96 rows.

**Did we store the data twice?** By the end of this guide, you'll be able to explain two ways that number could arise, find out which one happened, and explain why it matters for a forecast.

This project uses Node.js and SQL Server to teach the data side of machine learning operations (MLOps). The importer records which data arrived and what happened on each attempt. We'll use that record to explore how someone could reproduce a prediction months later.

## Learning path

| Start here | Learn to answer | Exercise |
|---|---|---|
| [1. Read one observation](#read-one-observation) | What does 0.05646 mean? | Trace one row from CSV to SQL. |
| [2. Change the input](#change-the-input) | Can identical measurements produce different versions? | Change one input at a time in Node.js. |
| [3. Reconstruct a retry](#reconstruct-a-retry) | Did we duplicate the data or count it twice? | Investigate an audit trail and a SQL join. |
| [4. Challenge a forecast](#challenge-a-forecast) | Which forecast was closer, and was the comparison fair? | Score two rules by hand. |
| [5. Build a gap detector](#build-a-gap-detector) | Can aligned readings still hide a missing interval? | Write a test first, then implement the rule. |

**Quick links** / [Local setup](#local-setup) / [SQL Server lab](#sql-server-lab) / [Source map](#source-map) / [Check your understanding](#check-your-understanding)

**Reading only?** All the data needed to work through the reasoning is on this page. If you have ten minutes, read lessons 1 and 3. If you prefer to start with the statistics, jump to lesson 4. Each exercise gives you a chance to predict an outcome before reading the answer.

**Working implementation** / CSV ingestion, validation, file fingerprints, dataset versions and audit records.

**Learning exercises** / Forecast comparison and gap detection. You will calculate or implement these yourself. They are outside the current import command.

## Local setup

Use the source checkout associated with this wiki. The repository root is the folder containing `package.json`, `src/` and `database/`. Run terminal commands there. You need Node.js 24 and npm for the JavaScript exercises. SQL Server is optional until the live lab. You can use the supplied data without access to a Proxmox or InfluxDB installation.

```sh
node --version
npm ci
npm test
npm run import:proxmox -- --dry-run examples/proxmox-cpu/synthetic.csv
```

`npm ci` installs the dependency versions recorded in `package-lock.json`. Installation needs package access. Once installed, the tests and dry run work offline. A dry run reads the file, checks each record and computes a summary without opening a database connection.

| Expected result | Why it matters |
|---|---|
| 48 rows | Two hours at 12 observations per hour on two hosts |
| 24 rows per host | Each machine contributes the same number of readings |
| `offGrid: 0` | Every timestamp lands on a five-minute boundary. Lesson 5 explains why a gap could still exist. |

The SHA-256 fingerprint of the supplied file with LF line endings is `e97e05e48be4d9a2707105dfd5bff2580e07697b78a08815c0322981a9f55372`. A changed fingerprint is a prompt to check the input bytes, including line endings.

## Source map

Paths on this page start at the root of either source checkout. Wiki pages live separately, so the guide names files directly.

| When you want to understand... | Open | Look for |
|---|---|---|
| Arguments, settings and connection lifetime | `src/cli/import-proxmox.js` | `main` and `connectionConfig` |
| The order of work | `src/pipelines/proxmox-cpu.js` | `importCpu` |
| Validation and file identity | `src/core/proxmox-cpu.js` | `prepareBatch` and `decodeRow` |
| What goes over the SQL connection | `src/database/ingestion.js` | `cpuTable` and `ingestionStore` |
| What remains after a failure | `database/HomelabMLOps.Database/` | `ops/` and `proxmox/Stored Procedures/` |
| How the rules are checked | `test/` | `proxmox-cpu.test.js`, `import-run.test.js` and `ingestion.test.js` |
| Why SQL owns the transaction | `docs/decisions/0001-ingestion.md` | Decision and trade-offs |

The **functional core** interprets the data. The **imperative shell** reads files, manages connections and records outcomes. A useful way to find the boundary is to ask which decisions you can check using only a handful of bytes in memory.

---

## Read one observation

**Lesson 1 of 5**

Suppose a colleague says "the server was at 0.05646." Before using the number, you need a unit, a time interval and a machine. Start at the sample file `examples/proxmox-cpu/synthetic.csv`. The lines beginning with `#` describe the export. The next line names the columns.

Here are the header and first data row. The initial blank field is part of this export format.

```csv
,result,table,_start,_stop,_time,_value,_field,_measurement,host,object
,,0,2025-01-06T00:00:00Z,2025-01-06T02:00:00Z,2025-01-06T00:05:00Z,0.05646,cpu,cpustat,node-a,nodes
```

The importer uses six fields from this row.

| CSV field | Value | How to read it |
|---|---|---|
| `host` | `node-a` | The machine being measured |
| `_time` | `2025-01-06T00:05:00Z` | End of the first five-minute window, in UTC |
| `_value` | `0.05646` | Mean CPU use as a fraction of capacity |
| `_measurement` | `cpustat` | Family of measurements |
| `_field` | `cpu` | CPU use. The same family can include other quantities. |
| `object` | `nodes` | Host-level measurement |

The mean during that window was **5.646%**. The export gives us no way to reconstruct the highest one-second reading. Even 0% for half a window and 11.292% for the other half would yield the same mean.

The sample mimics an export that has already been averaged. The importer assumes this meaning. It cannot determine the averaging method from timestamps alone. If the upstream query changes from mean to maximum, the numbers could still pass every range check.

### Trace the observation

Use the [source map](#source-map) to find each function. Follow the data in this order.

1. `main` reads the command. With `--dry-run` it skips opening a SQL connection.
2. `importCpu` reads the file as bytes. A live import first opens an audit record so a failed read can be recorded.
3. `prepareBatch` finds each column by name. `decodeRow` checks the series, host, UTC timestamp and CPU fraction. The output has three fields.

```js
{
  host: 'node-a',
  observedAtMs: 1736121900000,
  cpu: 0.05646
}
```

`observedAtMs` counts milliseconds since 1970-01-01 UTC. You can recover the human-readable time with `new Date(1736121900000).toISOString()`. During a dry run, the CLI prints the summary and stops.

**Step 4.** In a live run, `cpuTable` converts the time to a JavaScript Date and adds three values to a **table-valued parameter**. Think of it as a table passed into a stored procedure in one call. See the matching SQL type `proxmox.CpuUtilizationInput`.

**Step 5.** `ImportCpuUtilization` decides whether this file needs a new version. When it does, SQL adds that version's ID to each stored observation in `proxmox.CpuUtilization`.

### Why three fields become four

The database key combines `DatasetVersionId`, `Host` and `ObservedAtUtc`. A key answers "which measurements count as the same row?" Imagine a corrected export arrives tomorrow.

| Version | Host | UTC time | CPU fraction | Accept this key? |
|---|---|---|---:|---|
| 1 | node-a | 00:05 | 0.05646 | Yes, first observation |
| 1 | node-b | 00:05 | 0.09100 | Yes, another host |
| 1 | node-a | 00:05 | 0.06000 | No, conflicts with the first row |
| 2 | node-a | 00:05 | 0.06000 | Yes, new snapshot |

The last three rows illustrate possible inputs. Keeping the version in the key lets someone reproduce a calculation using the earlier value.

<details>
<summary>What would break if the key contained only the timestamp?</summary>

Two machines can report at the same instant. The second machine's observation would collide with the first. A corrected snapshot would also collide with its predecessor. A timestamp alone cannot identify the source or the snapshot.

</details>

**Try explaining it aloud.** What information did we keep, and which details disappeared when the source averaged five minutes of activity?

[Back to learning path](#learning-path) / [Next / Change the input](#change-the-input)

---

## Change the input

**Lesson 2 of 5**

A file can change while its measurements stay the same. A measurement can also be missing while its row is present. This lesson separates file identity, observation identity and data quality.

After [installing dependencies](#local-setup), enter `node` at the repository root. You should see a `>` prompt. Paste the following JavaScript into that prompt. Keep the same session open for all three experiments. Nothing here writes a file or contacts SQL Server.

```js
const { prepareBatch } = await import('./src/core/proxmox-cpu.js')
const header = 'host,_time,_value,_measurement,_field,object'
const point = (value, at = '00:05:00') =>
  ['node-a', '2025-01-06T' + at + 'Z', value, 'cpustat', 'cpu', 'nodes'].join(',')
const batch = (...rows) => Buffer.from([header, ...rows].join('\n'))
const inspect = bytes => {
  try {
    return prepareBatch(bytes)
  } catch (error) {
    return { message: error.message, read: error.rowsRead, rejected: error.rowsRejected }
  }
}
```

This is the **functional core** in isolation. We supply the bytes ourselves. The function returns data or reports a validation error. The **imperative shell** usually reads those bytes from disk and sends valid observations to SQL Server. Here we can vary one input at a time.

### Does blank mean idle?

```js
inspect(batch(point('0')))
inspect(batch(point('')))
inspect(batch(point('0.5'), point('1.2', '00:10:00')))
```

<details>
<summary>Predict the three outcomes, then compare</summary>

1. Zero means a measured idle CPU. One observation survives.
2. The empty value is rejected. JavaScript evaluates `Number('')` as zero, so the core also checks the original text.
3. The second reading claims 120% of the node's capacity in a series bounded by 0 and 1. The error reports two rows read, one rejected. The entire batch is withheld.

The all-or-nothing policy keeps the registered snapshot consistent with the file. An alternative importer might quarantine bad rows. It would need to retain enough information to reconstruct which subset was accepted.

</details>

### Do two different timestamps always make two keys?

```js
inspect(batch(point('0.1', '00:05:00.111001'), point('0.2', '00:05:00.111999')))
inspect(batch(point('0.1', '00:05:00.111001'), point('0.2', '00:05:00.112000')))
```

<details>
<summary>Which pair can SQL represent?</summary>

The first pair collapses into the same millisecond in JavaScript. Both would reach SQL as `00:05:00.111` for the same host and version. The core rejects the duplicate.

The second pair occupies two distinct milliseconds. Both observations are retained, with `offGrid` equal to 2. A time can be representable and still fall outside the expected five-minute boundaries.

</details>

### Same observations, same version?

```js
const lf = batch(point('0.5'))
const crlf = Buffer.from(lf.toString().replaceAll('\n', '\r\n'))
const first = prepareBatch(lf)
const second = prepareBatch(crlf)
JSON.stringify(first.observations) === JSON.stringify(second.observations)
first.summary.sha256 === second.summary.sha256
```

<details>
<summary>Why do these comparisons disagree?</summary>

They return `true` and `false`. The CSV parser understands both line endings, but SHA-256 sees different bytes. The current version policy would accept the two files as distinct snapshots of the same logical dataset. Renaming the file without changing its bytes would reuse the version.

A different policy could hash normalized observations. You would first need to define a stable row order, timestamp precision, number format and treatment of metadata.

</details>

Enter `.exit` to leave Node. Open the unit tests in `test/proxmox-cpu.test.js` and find the test that protects each behavior. A test turns a prediction into a rule the next developer can run.

**What have we established?** We know how the core interprets the bytes. Only a live database can demonstrate whether the transaction actually commits and whether a retry reuses the version.

[Back to learning path](#learning-path) / [Next / Reconstruct a retry](#reconstruct-a-retry)

---

## Reconstruct a retry

**Lesson 3 of 5**

A client sends 48 rows. The server commits. The client loses the reply and starts another attempt. The second run says `Skipped`. Was anything lost?

### Separate four questions

| Question | SQL table | What one row means |
|---|---|---|
| What are we collecting? | `data.Dataset` | A named series, such as node CPU utilization |
| Which snapshot? | `data.DatasetVersion` | A file digest within one dataset, with its own version ID |
| What did the importer try? | `ops.ImportRun` | An attempt that reached the audit log |
| What did we store? | `proxmox.CpuUtilization` | One measurement for a host and time within a version |

A version number counts snapshots within a dataset. A version ID identifies one specific snapshot in this database. An import run ID identifies an attempt. The numbers can happen to match on a fresh database. They serve different purposes.

### Find the point where a retry becomes safe

| At this point | What exists in SQL Server? |
|---|---|
| The attempt begins | A committed `Running` audit row |
| A new file is being stored | A transaction groups the version, all its readings and the final status |
| The transaction commits | One complete version and a `Completed` run |
| The identical file arrives again | A new run links to that version with status `Skipped` |
| A write fails before commit | SQL rolls back the pending writes, then attempts to record the failure |

Read `StartImportRun`, then follow `BEGIN TRANSACTION` through `ImportCpuUtilization`.

- **Before the transaction**, the attempt already exists. This is why a failed import can leave an explanation behind.
- **Inside the transaction**, two workers importing the same dataset must take turns at the digest check. Without coordination, both could see an absent hash and choose the same next version number. Unique constraints provide a second line of defense.
- **On commit**, the new version, its rows and the final audit update become visible together. If the digest exists, only the audit row needs updating.
- **After a lost reply**, the client may try to mark the run failed. `FailImportRun` updates only rows still marked `Running`. A committed result survives that late message.

The stored observations are **idempotent** for identical bytes within a dataset. Repeating the import leaves the same observations. The audit log deliberately grows with each attempt.

### Work the incident

Assume a fresh demo database. Here are two illustrative rows from the audit log. The numbers are chosen to keep the identifiers distinct.

| Run ID | Version ID | Status | Read | Imported | Rejected |
|---:|---:|---|---:|---:|---:|
| 41 | 7 | Completed | 48 | 48 | 0 |
| 42 | 7 | Skipped | 48 | 0 | 0 |

**Predict** how many rows the following query returns in its count. Both attempts refer to version 7, which holds 48 observations.

```sql
SELECT COUNT_BIG(*) AS JoinedRows
FROM ops.ImportRun AS r
JOIN proxmox.CpuUtilization AS c
  ON c.DatasetVersionId = r.DatasetVersionId
WHERE r.DatasetVersionId = 7;
```

<details>
<summary>Why can a correct import produce a count of 96?</summary>

The join pairs each measurement with both attempts. That produces 2 times 48 rows. SQL has stored only 48 measurements. Training on this join would give more weight to snapshots with more retries.

To count measurements, start from the table whose rows represent measurements. Use the actual version ID from your database.

```sql
SELECT DatasetVersionId, Host, COUNT_BIG(*) AS Measurements
FROM proxmox.CpuUtilization
GROUP BY DatasetVersionId, Host
ORDER BY DatasetVersionId, Host;
```

For version 7, expect 24 per host. The inspection script in `examples/proxmox-cpu/inspect.sql` applies this same principle.

</details>

### A second way to get 96

Suppose someone changed only the line endings and imported again. Within this dataset the second digest would create a new version with another 48 observations. A count across versions could genuinely return 96 stored rows. Group by version before deciding what happened.

| Observed result | Explanation | Next move |
|---|---|---|
| One version with 48 observations, two attempts, 96 joined rows | The join multiplied the rows | Count observations independently of attempts |
| Two versions with 48 observations each | Two snapshots were stored | Compare digests and source files, then choose one snapshot for the experiment |

A different digest alone cannot explain which bytes changed.

### Optional live lab

Follow [the isolated SQL Server setup](#sql-server-lab) in `SqlMlopsDemo`. Run the same sample twice and inspect both result sets. Record which IDs stayed the same. If both attempts say `Skipped`, look for an earlier successful import.

**What if the status stays Running?** A process can stop before it sends a final status. Look up the run and the dataset digest before deciding what to retry. A stale status alone cannot tell you why the process stopped.

**What if a colleague gets a different version ID?** Two databases can allocate different IDs for identical bytes. Compare the dataset name and SHA-256 across databases. Record the code revision as well, since a different importer can interpret the same bytes differently.

[Back to learning path](#learning-path) / [Next / Challenge a forecast](#challenge-a-forecast)

---

## Challenge a forecast

**Lesson 4 of 5**

The first rows of the sample file `examples/proxmox-cpu/synthetic.csv` give us a forecasting problem we can solve by hand. At 00:15 UTC, estimate node-a's CPU use for the five-minute window ending at 00:20. Assume each completed reading is available immediately.

| Window end | CPU fraction | CPU percent |
|---|---:|---:|
| 00:05 | 0.05646 | 5.646% |
| 00:10 | 0.05900 | 5.900% |
| 00:15 | 0.05608 | 5.608% |
| 00:20 | Hidden until we score | ? |

### Make a prediction before looking ahead

A **baseline** is a simple rule we use as a point of comparison. Try two.

1. **Persistence** carries the most recent reading forward. It predicts 5.608%.
2. **Moving average** takes the mean of the last three readings. It predicts (5.646 + 5.900 + 5.608) / 3 = 5.718%.

The three-reading window keeps the arithmetic short. Its length is a choice we would evaluate on historical data. Which rule do you expect to win if the CPU load starts falling?

<details>
<summary>Reveal the actual reading and score both forecasts</summary>

The actual value was 0.04947, or 4.947%. **Absolute error** is the distance between a prediction and the observation. A miss in either direction counts.

| Rule | Forecast | Absolute error in percentage points |
|---|---:|---:|
| Persistence | 5.608% | 0.661 |
| Moving average | 5.718% | 0.771 |

Persistence was closer for this window. A single result cannot establish which rule usually wins. To compare the rules, score both at the same eligible times and average each rule's absolute errors. This is **mean absolute error**, often abbreviated MAE.

</details>

### Move the clock forward five minutes

The 00:20 reading is now known. Use it to predict 00:25. For the moving average, drop 00:05 and use 00:10, 00:15 and 00:20.

<details>
<summary>Check your arithmetic</summary>

The observed value at 00:25 was 4.319%. Persistence predicted 4.947%, an error of 0.628 percentage points. The moving average predicted 5.485%, an error of 1.166 points.

Across these two windows, persistence has MAE (0.661 + 0.628) / 2 = 0.6445 points. The moving average has MAE (0.771 + 1.166) / 2 = 0.9685 points.

For a case where smoothing wins, use the spike in the sample. At 01:00 the three most recent values were 5.890%, 5.526% and 26.843%. The 01:05 observation was 4.255%. The three-point mean predicts 12.753%, closer than persistence at 26.843%. Both miss by a wide margin.

</details>

### Now remove 00:10

Imagine the collector stopped sending data for one interval. The remaining times are 00:05, 00:15, 00:20 and 00:25.

Every timestamp still lands on a five-minute boundary. The dry run can report `offGrid: 0` and the series can still have a gap. **Alignment** asks whether each reported time belongs on the schedule. **Completeness** asks whether all the expected times are present.

A row-based average over the three readings preceding 00:25 would quietly reach back to 00:05. Its input now spans a different period. One defensible first policy is to skip that forecast until there are three consecutive readings. Report how many predictions the policy excludes.

### From a calculation to an experiment

To reproduce this comparison later, record the dataset version and digest, code revision, host, forecast horizon, history length, gap policy, evaluation dates and metric units. A useful question for review is "What could the predictor have known at that instant?"

Including the value at 00:20 in a prediction **for** 00:20 is called **data leakage**. The computation uses an answer it would not have in service. Sorting by time helps, but the exact boundary of the calculation still matters.

These calculations are exercises. The application currently imports observations. Building and evaluating forecasting rules is future work.

[Back to learning path](#learning-path) / [Next / Build a gap detector](#build-a-gap-detector)

---

## Build a gap detector

**Lesson 5 of 5**

A colleague asks whether the readings are evenly spaced. You have already seen that `offGrid: 0` cannot answer that question. Build a small gap detector in a local scratch folder or a learning branch. This exercise leaves ingestion and the stored observations alone.

### Define the rule before coding

Given observations from **one dataset version**, report missing five-minute readings **between** observed times for each host. Use only readings on the expected grid. Return the host, the times immediately before and after each gap, and the count of missing readings.

| Host | Received window ends | Expected result |
|---|---|---|
| a | 00:05, 00:15 | One missing reading at 00:10 |
| b | 00:10, 00:15 | No internal gap |

Pooling these readings would hide a's gap. Also, we cannot infer whether b should have reported at 00:05 without a declared monitoring start time.

### Write the example as a test

Create a folder named `practice` in your local checkout. Save the following as `practice/gaps.test.mjs`.

```js
import assert from 'node:assert/strict';
import { test } from 'node:test';
import { findGaps } from './gaps.mjs';

const minute = 60_000;
const point = (host, minutes) => ({ host, observedAtMs: minutes * minute });

test('another host and a partial window cannot fill a missing reading', () => {
  const input = [point('a', 15), point('b', 10), point('a', 5), point('a', 9), point('b', 15)];
  const original = structuredClone(input);
  assert.deepEqual(findGaps(input), [
    { host: 'a', beforeMs: 5 * minute, afterMs: 15 * minute, missing: 1 }
  ]);
  assert.deepEqual(input, original);
});
```

The test uses minutes after the Unix epoch so you can see the intervals without doing calendar arithmetic. It deliberately supplies rows out of order.

Create `practice/gaps.mjs` with a first attempt.

```js
export function findGaps(observations) {
  return [];
}
```

Run this from the repository root.

```sh
node --test practice/gaps.test.mjs
```

Expect a failing assertion showing the missing result. That confirms your example can distinguish an implementation that simply reports no problems.

### Work out the algorithm

Start with one host and the times 5 and 15. Ten minutes elapsed. Divide by five to get two expected steps. The reading at 15 accounts for one of them, so one is missing.

Try implementing the rule now. Which values must you keep between iterations? How will you avoid sorting the caller's original array in place?

<details>
<summary>One possible implementation for practice/gaps.mjs</summary>

```js
const WINDOW_MS = 5 * 60 * 1_000;

export function findGaps(observations) {
  const lastTime = new Map();
  const gaps = [];
  const ordered = observations
    .filter(row => row.observedAtMs % WINDOW_MS === 0)
    .sort((a, b) => a.observedAtMs - b.observedAtMs);

  for (const { host, observedAtMs: afterMs } of ordered) {
    const beforeMs = lastTime.get(host);
    if (beforeMs !== undefined) {
      const missing = (afterMs - beforeMs) / WINDOW_MS - 1;
      if (missing > 0) gaps.push({ host, beforeMs, afterMs, missing });
    }
    lastTime.set(host, afterMs);
  }
  return gaps;
}
```

`filter` produces a new array, so sorting leaves the input order intact. The map tracks one previous time per host. A timestamp of zero is valid, which is why the code checks for `undefined`. The function assumes validated observations from one snapshot. It cannot tell you why the collector missed a window.

Run the command again. The supplied case should pass.

</details>

### Connect the new rule to the sample

Save this as `practice/try-gaps.mjs`. Use `node practice/try-gaps.mjs` from the root.

```js
import { readFile } from 'node:fs/promises';
import { prepareBatch } from '../src/core/proxmox-cpu.js';
import { findGaps } from './gaps.mjs';

const bytes = await readFile('examples/proxmox-cpu/synthetic.csv');
const { observations } = prepareBatch(bytes);
console.log(findGaps(observations));

const withoutOne = observations.filter(row =>
  !(row.host === 'node-a' && row.observedAtMs === Date.parse('2025-01-06T00:10:00Z'))
);
console.log(findGaps(withoutOne));
```

Expect an empty list first and one missing reading for node-a second. The CSV stays untouched. File access belongs in this small script, while the rule can be exercised entirely from memory.

### Transfer the idea

- **Extend the test.** Use 00:05 and 00:25. You should find three missing readings. Add a case with only one reading and explain why an empty result is inconclusive.
- **Think in SQL.** Which columns would you partition by for `LAG(ObservedAtUtc)`? Use both version and host, order by time, and apply the same grid policy before calculating the previous time.
- **Make a modeling decision.** Should a forecast immediately after an outage use older history? State the prediction horizon and the minimum consecutive history first. Then decide whether the prediction is eligible.

When you can explain why a successful import can still contain a time gap, you are ready to design a profiling step.

[Back to learning path](#learning-path) / [Next / Check your understanding](#check-your-understanding)

---

## Check your understanding

**A colleague wants to reproduce your forecast on another machine. What do you send them?** Try writing down the minimum information before opening the answer.

<details>
<summary>Compare your list</summary>

| Record | What it lets someone recover |
|---|---|
| Dataset name, original file and SHA-256 | The exact bytes even if the destination allocates different IDs |
| Source revision and dependency lockfile | The code that interpreted those bytes |
| Host, UTC date range and clock boundaries | Which observations were eligible |
| Forecast horizon, history length and gap policy | Which earlier values could inform each prediction |
| Evaluation times, baseline and error units | A fair comparison against the original result |

A version ID is useful inside its database. A digest helps check a file once you have it. Neither can reconstruct a missing source file.

</details>

### Apply the idea elsewhere

Imagine the next dataset records a room's temperature every five minutes. Two sensors can report at the same time. A technician replaces one sensor halfway through the month. What would you use as the observation key? Which CPU-specific rule would make the data unusable?

<details>
<summary>One defensible design</summary>

Keep a stable sensor identity in the key alongside the version and UTC time. Record location and installation dates separately so two sensors in the same room remain distinguishable. Preserve the unit and decide how replacements affect comparisons. A temperature of 22 degrees Celsius is ordinary, but the CPU fraction check would reject it. Keep the general version and audit concepts and design a separate temperature validator and storage procedure.

</details>

You have reached the goal of the guide if you can explain why **a successful import, a complete time series and a fair prediction are three separate claims**, and choose evidence for each one.

[Back to learning path](#learning-path) / [Try the SQL Server lab](#sql-server-lab)

---

## SQL Server lab

This optional exercise connects the explanation in [lesson 3](#reconstruct-a-retry) to a live database. Complete [local setup](#local-setup) first.

### Publish to an isolated database

Use SQL Server 2022 with SQL authentication, a reachable TCP endpoint and a certificate your client trusts. In VS Code with SQL database project support and the .NET SDK installed, open `database/HomelabMLOps.Database/HomelabMLOps.Database.sqlproj`. Build it, choose Publish and target a fresh database named **SqlMlopsDemo**. Review the generated script and publish with a deployment account.

Use a separate database for this exercise. The importer assigns every export to the logical dataset `proxmox-cpu-utilization`, including synthetic exports.

Ask the SQL administrator to provision a dedicated SQL login for this demo. For an existing login named `svc_sql_mlops_demo`, run the following once as an administrator after publishing.

```sql
USE [SqlMlopsDemo];
GO
CREATE USER [svc_sql_mlops_demo] FOR LOGIN [svc_sql_mlops_demo];
ALTER ROLE [mlops_ingestion] ADD MEMBER [svc_sql_mlops_demo];
GO
```

The role can execute the ingestion procedures and use the table type. Use a separate reader or administrator to inspect the tables.

### Configure the CLI

In a fresh checkout, create a local, Git-ignored `.env` with the settings below. Substitute your actual endpoint, port and credentials. Keep any existing project credentials separate. Environment variables already set in your shell take precedence. Confirm the database is SqlMlopsDemo before importing. If omitted, SQL_DATABASE defaults to HomeLabMLOps.

```dotenv
SQL_SERVER=your-sql-host
SQL_PORT=1433
SQL_DATABASE=SqlMlopsDemo
SQL_USER=svc_sql_mlops_demo
SQL_PASSWORD="replace-locally"
SQL_TRUST_CERT=false
```

### Run the same command twice

```sh
npm run import:proxmox -- examples/proxmox-cpu/synthetic.csv
npm run import:proxmox -- examples/proxmox-cpu/synthetic.csv
```

Look for Completed then Skipped. ImportRunId should change. DatasetVersionId should stay the same. The second attempt should report zero rows imported. If an earlier demo already loaded the file, both attempts can be skipped.

### Inspect the database

Run the following queries from `examples/proxmox-cpu/inspect.sql` using a reader or administrator connected to `SqlMlopsDemo`. The first result lists attempts. The second groups stored rows by version and host. Expect two rows of 24 observations each for the new version.

```sql
-- Run with read access in the demo database.
IF DB_NAME() <> N'SqlMlopsDemo'
    THROW 51020, 'Connect to SqlMlopsDemo first.', 1;

SELECT r.ImportRunId, r.[Status], r.DatasetVersionId, v.VersionNumber,
       r.RowsRead, r.RowsImported, r.RowsRejected, r.ErrorMessage
FROM [ops].[ImportRun] AS r
JOIN [data].[Dataset] AS d ON d.DatasetId = r.DatasetId
-- Keep failed attempts visible even when no version was created.
LEFT JOIN [data].[DatasetVersion] AS v ON v.DatasetVersionId = r.DatasetVersionId
WHERE d.[Name] = N'proxmox-cpu-utilization'
  AND r.SourceReference = N'synthetic.csv'
ORDER BY r.ImportRunId;

-- Aggregate observations independently of attempts so retries cannot multiply counts.
SELECT v.DatasetVersionId, v.VersionNumber, c.[Host], COUNT_BIG(*) AS Observations,
       MIN(c.ObservedAtUtc) AS FirstUtc, MAX(c.ObservedAtUtc) AS LastUtc
FROM [data].[DatasetVersion] AS v
JOIN [data].[Dataset] AS d ON d.DatasetId = v.DatasetId
JOIN [proxmox].[CpuUtilization] AS c ON c.DatasetVersionId = v.DatasetVersionId
WHERE d.[Name] = N'proxmox-cpu-utilization'
  AND v.SourceReference = N'synthetic.csv'
GROUP BY v.DatasetVersionId, v.VersionNumber, c.[Host]
ORDER BY v.VersionNumber, c.[Host];
```

If the CLI reports a connection error before an import ID appears, check server, port, certificate and credentials. If an ID appears, inspect the corresponding audit row before retrying. A disconnected client can leave a run marked Running.

### What counts as success?

On a fresh database, the first attempt imports 48 rows. The second reads 48 rows and imports zero. Both runs refer to the same version. The second result set contains one row per host with 24 observations each.

This demonstrates sequential retry behavior. The exercise does not simulate a dropped connection, concurrent writers or rollback during an interrupted SQL transaction.

[Return to the retry investigation](#reconstruct-a-retry) / [Back to learning path](#learning-path)
