# TE Bitstream Speed Optimization Monitor

This hourly process watches the Speed Optimization run in `[RPA_Statistics].[dbo].[SpeedOptimization_Landlines]`. It re-triggers the run when the run stalls or its failure rate is too high.

## Deployment checklist
1. Run `Speed optmization code\Database\SpeedOptimization_Landlines.sql` once. It creates the landlines table and the monitor log table.
2. Publish the updated **Speed Optimization** project. It now reads `Config.json` from its project folder and takes a new optional `runDate` input argument.
3. Check `Config.json` in this folder before publishing:
   - `speedOptimizationReleaseName` must match the Speed Optimization **process name in Orchestrator** exactly. The monitor uses it to find running jobs to kill.
   - `speedOptimizationReleaseKey`, `organizationUnitId` (folder id) and `orchestratorUrl` are copied from the existing `retriggerSpeed7.xaml`.
   - `retriggerFolder` is a share that both robots can read and write. The monitor creates it if it is missing.
4. In Orchestrator, add a trigger that runs **every hour**. Pause or disable it from 07:00 to 09:00. That window is not handled in code.
5. This project is a background process (`requiresUserInteraction: false`). It can run on the same robot while Speed Optimization holds the session.

## Logic (all values come from Config.json)
- **Target date:** before `dayCutoverHour` (07) the monitor checks yesterday's run; otherwise it checks today's.
- **Stalled:** nothing has been processed for `inactivityMinutes` (60). "Last activity" is `MAX(processing_date)`. If nothing has succeeded yet, it falls back to the insertion time.
- **If stalled and some rows still have `status` NULL:** re-trigger the failed and NULL landlines.
- **If stalled and no NULL rows:** re-trigger the failed landlines only when the failure rate is at least `failureRateThreshold` (0.10).
- **Re-trigger limit:** at most `maxRetriggersPerRunDate` (2) re-triggers per run date. The count comes from `SpeedOptimization_Monitor_Log`. When the limit is reached, you get an email instead.
- **Kill before start:** `Kill_Running_Job.xaml` kills any running Speed Optimization job and waits until it has stopped (`killWaitTimeoutSeconds`). Then `retriggerSpeed7.xaml` starts a new job.
- **Re-trigger input:** the rows are split by `sequence_number` into 4 DataTables (an empty one for any sequence with nothing to redo). `retriggerSpeed7.xaml` writes each table to a CSV in `retriggerFolder`. It then calls the same StartJobs API with `isRetrigger=true` and `runDate`, and sets `batchN_success="Yes"` for empty sequences so they are skipped.

Package versions match the Speed Optimization project exactly.
