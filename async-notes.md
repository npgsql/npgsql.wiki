To implement:

* NotificationThread enable/disable?
* Preloader support (ExecuteReader)
* Cancellation (with token)
* Timeout

Other:
* The CommandBehavior param needs to be stored in the state object
* Optimize AsyncResult (not virtual extension points, #if DEBUG on checks?)
* What should I do with the auto-dereference that happens with a single result stored procedure reference?
* Provide tasks in NET 4.0 with Bcl.Async?

Done:

Pretty much unrelated:
* PGUtil.ReadInt32 (and friends?) allocate a buffer for *every* read, this causes lots of garbage collection etc. Have a buffer on the connector.
* ExecuteReader closes the connection if requested, event on errors. Is this correct behavior?
* Optimization to ExecuteNonQuery: don't build a reader (mentioned here: http://msdn.microsoft.com/en-us/library/ms971481.aspx)