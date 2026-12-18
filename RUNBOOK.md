# Runbook: the nightly rain pipeline failed

## Step 1: Find the first failed task
Ignore `upstream_failed` tasks: they did not run. Find the first `failed` task and open its log.

## Step 2: Read the error in the log
Find the last error line.

## Step 3: Decide: retry, or fix the input first

| Error in the log | What it means | Action |
|---|---|---|
| `AirflowTaskTimeout` | The source was slow. The data may be fine. | **Retry.** Rerun once the source responds normally. Do not change the file. |
| `KeyError … required column(s) missing` | The file itself is wrong. A retry will fail the same way. | **Fix the input first.** Ask the source for a corrected file, put it in place, then rerun. |

## Step 4: Prove nothing was duplicated
Run `python recover.py`: `duplicates: none`, and the expected number of rows.
