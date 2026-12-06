# When you're making software

Pick something a person actually does with the software and one way it could go badly for them. Write down what they should get back in each case. Pick checks for what you're changing. Start with the project's existing commands, fixtures, and release rules.

- **Interface.** Go in the way a user would. Check the state after the action, including keyboard use, where focus goes, and whether the user can get back to their work. If you don't have the right device, assistive technology, or host, leave a manual check.
- **Saves, migrations, and overlapping edits.** Use throwaway copies with realistic structure and stable IDs. Where it applies, try an old file, interrupt a write, reopen or restore, retry the same operation, and make an overlapping edit. Check the recovered content, ordering, and metadata. Keep a recovery path you know works.
- **Export, privacy, and permissions.** Open what was actually written in a second reader when you can. Put a made-up private marker just outside the selected content and look for it in the output. Check the destination, minimum access, and what happens offline against what you promised.
- **Dependencies, distribution, and deployment.** Use maintained tools before adding your own. Check changes to pinned versions, provenance, licenses, native components, and notices. Respect release holds. Compare the revision embedded in the package to the intended source, run the package with a separate test profile, and deliver those same bytes. A fresh checksum on an old build is a good way to see if your check catches the wrong package.

## Make the code easy to follow

Use names and control flow that show what happens. If a comment has to walk someone through the code line by line, simplify the code first. Use short comments for constraints, ordering, and workarounds whose purpose isn’t obvious. Update or remove them when the reason changes.

```js
// The note may have changed while classification was running.
// Don't apply tags based on an older draft.
if (result.revision !== note.revision) return;
```

## Do these checks for interactive or data-heavy work

**Follow the work before you write the fix.** Pick a frequent action and trace it from input to visible result and saved state. Count the records it visits, views it invalidates, bytes it serializes, and where it waits on IPC or I/O. Include work it queues for later. Routine work should grow with what changed or what's visible. Say which operations really do need the whole dataset. Cut unnecessary traversal and redraws where they start. Keep necessary expensive computation, serialization, and I/O out of input handling. A cache hit or a faster computer doesn't tell you how the work scales.

**Decide what numbers would pass.** Before implementation, record limits and units for latency, memory, and CPU. Include target hardware, fixture sizes, how fast and how long you'll interact, and how you'll measure. Say where latency ends and which percentile you're using, what counts toward peak memory across the process tree, and when you'll sample CPU. Measure background work until the queue empties. Use a short repeatable scenario on small and large fixtures. Keep editing as the dataset grows, then finish with a burst. A few runs can cover several checks.

**Make repeated saves do less work without losing edits.** Combine compatible changes and pending saves within a bounded interval. Preserve independent edits and their order. Define when a revision is safe to acknowledge as durable. An old save finishing late must not undo newer state. On close, flush through the last accepted edit or report the failure before saying it saved. Test a burst while a save is in flight, immediate close and reopen, and interruption on both sides of the durable acknowledgment. Compare recovered values, IDs, and revision independently against what you promised. Make sure failures are visible and retries keep the edits.

**Measure the package the user will run.** Freeze the bytes, then run the planned scenario through the shipped entry point. Put input-to-visible latency, peak memory, CPU, and work counts next to the limits and workload you chose. To test a single-record edit, keep the edit and viewport the same while adding unrelated records. Count records visited or bytes serialized for each input, including deferred jobs. In an isolated control build, make each input serialize the whole collection. The same check has to fail that build for doing too much work and pass the candidate. One control that catches it is enough.

**Keep the result short enough to use.** For each criterion, record expected and observed results, the package identity, hardware, method, and where the evidence is. Fix failures and rerun affected checks. If a check doesn't apply, explain why based on how the software works. If you lack the target, package, workload, or measurement, leave the criterion open or blocked and say exactly what to rerun. Call it done when every applicable check has passed.

**Make each test earn its keep.** Run focused checks while editing and the applicable final suite after integration. Show that a critical check fails on the old version, a bad fixture, or one targeted mutation. Keep that regression case. Add property, state-machine, differential, sustained-use, or fault-injection tests when the failure calls for them. Two tests that use the same broken parser can agree all day. Test each distinct failure path; you don't need a separate immediate-close test for every field that uses the same save path. An old save finishing late is a different failure and needs its own check.

**Make each piece of code earn its keep, too.** Follow the existing callers and formats before adding machinery. Remove duplication and unused additions within the change. Put the reason for a fragile rule where the next person could break it. Prefer commands someone can rerun locally, one authoritative change set, and one verified build. Reuse results only if the source, dependencies, configuration, fixtures, and environment that matter to the claim still match. Check what the user authorized before you spend hosted minutes, artifact retention, or paid inference.

**Say exactly what you know before release.** Did the unit tests pass? Did the developer build run? Did you test the package? Did the user authorize public release? Record each only if you actually checked it or got authorization. A simulated storage fault can't tell you what will survive a physical power cut. Write any remaining manual check so someone with the right setup can repeat it.

## Before you trust the runner

Use a throwaway fixture. Check the runtime you say you support against the one the runner actually uses, plus the subprocess, filesystem, and display access it needs. Exercise its real argument parser. Check that each mode's deadline fits the supervisor's limits, including time to stage the run. Check which artifact it selects, what environment reaches it, whether failures return a failure status, and whether timeout cleans up the children it started. A stub workload is enough for this. Keep each check's exit status and observation. When they disagree, find out whether the product, the test's idea of the right answer, or a missing capability is at fault. Leave it open if you can't tell. A later pass doesn't erase an earlier failure.

For unattended GUI work, use a private display and a disposable profile. Put the guard on every way into the app, including tests that launch it directly. Check that refusal and cleanup work before spending time on the expensive run. If the operator puts GUI work on hold, that applies to every launcher. Keep doing any headless work that's allowed and name the native behavior someone still needs to observe.

If you say it works through a long session, keep one process tree alive while the dataset grows. Edit and use the background features in the claim until their queues drain. Measure the largest backlog and how long it takes to drain alongside the other budgets. Restarting between rounds tells you about recovery. If the user defers package or GUI work, deliver the source change they asked for and leave those claims open.

Resolve staging and output paths from one project root. For each attempt, list the throwaway outputs and keep regression fixtures, delivered artifacts, and user data. Clean up only your own disposable outputs after everything using them has finished. If cleanup and launch can race, use a lock or list what needs cleaning and leave it for later. Check that the documented launch commands still match the parser and respect any holds.
