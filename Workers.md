Workers are little self-contained job processors. They're so cute. Workers spend their whole lives in a little loop:

1. Turbocharged.Beanstalk calls `reserve`
2. The job is passed to your `Func<IWorker, Job, Task>` function (WorkerFunc), which calls:
   1. `touch`, optionally
   2. `delete`, `release`, or `bury`
3. Back to step 1

Stop the worker by disposing the return value of `ConnectWorkerAsync` (it returns a `Task<IDisposable>`, so you must await it to get the disposal token).

## Scheduling

By default, your WorkerFunc will be called in the same SynchronizationContext as `ConnectWorkerAsync` was called in. If you don't need this, you can explicitly to be the default TaskScheduler:

```c#
var options = new WorkerOptions {
    TaskScheduler = TaskScheduler.Default,
}

// myWorkerFuncAsync gets called without the current SynchronizationContext
var worker = await BeanstalkConnection.ConnectWorkerAsync(config, options, myWorkerFuncAsync);
```


## Multiple Workers

You can have several workers operating on the same connection. By setting `NumberOfWorkers > 1`, multiple reserve commands will be issued, and your WorkerFunc could be called multiple times simultaneously. If jobs are not CPU-bound, then you can probably increase job throughput this way.

Because of this, the `IWorker` interface doesn't expose very many commands. Another reserve command may be blocking the connection, so it would not return until your job is about to time out.

If you need to call other methods within a worker, you must open a second BeanstalkConnection.