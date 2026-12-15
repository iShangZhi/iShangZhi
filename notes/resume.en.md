[← Profile](../README.en.md) · [简体中文](resume.md)

# The tests finished, but the agent went offline

In this design example, one agent runs tests and another posts the results on a code review. In the morning, all you see is a log line saying `tests passed` and an unfinished task.

**Reusing test results and retrying a comment are separate decisions.**

### Check the evidence

Store the report, commit ID, test command, environment fingerprint and exit code outside the sandbox. The next agent checks the report for completeness and compares the inputs.

- Only the log survived. Rerun repeatable tests in isolation.
- The report covers `a17c`, but the review now points to `b82d`. Test the new commit and retain the old report for reference.
- The inputs match and the complete report shows success. Reuse it and check publication status.

### Reconcile the comment

A network failure after posting but before acknowledgement can lead to duplicate comments on retry.

Give each publication a stable ID such as `review-42/a17c/report-7` and include it in the comment. On recovery, check the target review for a matching author, ID and report. If found, save the comment link and finish.

An empty result may reflect a sync delay. If the API supports idempotency keys, retry with the original key. Otherwise pause for human confirmation. A lookup alone cannot prevent two workers from posting concurrently.

### Test the design

Interrupt execution after the comment is created but before the receipt is saved. Recover twice. Expect exactly one matching comment and a task record linking to it. Then change the commit ID and verify that the old report cannot approve the new revision.
