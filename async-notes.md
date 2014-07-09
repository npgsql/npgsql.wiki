To implement:

* NotificationThread enable/disable?
* Preloader support (ExecuteReader)
* Cancellation (with token)
* Timeout

Other:
* Where to store the CommandBehavior? In the command it's definitely safe, but are we supposed to support multiple queries on different commands on the same connection?
* What should I do with the auto-dereference that happens with a single result stored procedure reference?
* Provide tasks in NET 4.0 with Bcl.Async?

ExecuteReader closes the connection if requested, event on errors. Is this correct behavior?
