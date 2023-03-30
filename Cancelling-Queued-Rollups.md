This question originally came up in [a discussion](../discussions/139), but it's a useful tidbit if there are ever any "stuck" Rollup jobs. You can run the following in Anonymous Apex to get rid of these:

```java
List<AsyncApexJob> queuedJobs = [
  SELECT Id
  FROM AsyncApexJob
  WHERE Status IN ('Queued', 'Processing')
  AND ApexClass.Name IN ('RollupAsyncProcessor', 'RollupDeferredFullRecalcProcessor', 'RollupFullBatchRecalculator')
  LIMIT 30
];
for (AsyncApexJob job : queuedJobs) {
  try {
      System.abortJob(job.Id);
  } catch (Exception e) { }
}
```
