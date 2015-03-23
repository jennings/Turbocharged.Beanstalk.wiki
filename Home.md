**Turbocharged.Beanstalk** is a .NET client for [Beanstalk](http://kr.github.io/beanstalkd/), an outrageously simple job queue.

Just about everything in Turbocharged.Beanstalk returns a `Task<T>` and is meant to play quite nicely with C#'s async/await keywords.

The rules of the road:

* Producers are meant for inserting jobs, consumers are meant for reserving jobs.

* An `IProducer` can be shared among many callers. Producer calls do not block.

* An `IConsumer` can be shared, but be aware that a call to `ReserveAsync` will block future calls on the connection until:
  * A job is reserved
  * The server responds with DEADLINE_SOON (ReserveAsync returns null)
  * The reserve command times out

* A worker is a dedicated TCP connection which reserves jobs in a loop. A worker calls a delegate you provide as soon as a job is reserved. You dispose the worker to stop the connection.