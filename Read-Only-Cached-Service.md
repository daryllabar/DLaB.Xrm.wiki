The [ReadOnlyCachedService ](../blob/master/DLaB.Xrm.Core/ReadOnlyCachedService.cs)is an IOrganizationService wrapper that caches Retrieve and RetrieveMultiple requests, and uses the result from the cache until they are invalidated (defaults to 2 hours).  This is designed to be used when dealing with data that very rarely changes, like, retrieving app settings, or a product, or a system user, or the roles of a system user.

**Things to Note:**
* The caching is performed by converting the given query to a string and using it as a key to determine if the results already exist in the cache, and if not it executes the query and stores the results in the cache.
* Uses the [MemoryCache](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.caching.memorycache) as defined by the IDLaBXrmConfig interface.
* `Retrieve()`s, `QueryExpressions` and `QueryByAttribute` requests all change the column set's all columns flag to true.  Therefore any requests that differ only by the columns retrieved, will utilize the same key and cached data.
* A Guid prefix (`{7041D6DF-13AE-4101-934C-BBB5D9409851}-`) is added to the cache key to ensure it doesn't interact with other users of the cache.
* The `ReadOnlyCachedService` can be inherited to allow for:
  * Specifying a different cache by overriding the `GetCache()` method
  * Specify a different expiration time by overriding the `GetExpirationTime()` method
  * Specifying a different method of determining a key by overriding the `GetKey()` method.
* Since an in memory cache is used, the results of the cache are cloned to ensure the cache itself can't be altered.
* If used in a plugin, each plugin registration on each webserver will have it's own domain.  Therefore it may take some time before every possible domain has been cached.  Also this makes it difficult to clear the cache if you need to.  I believe adding a secure config or un-secure config setting will cause a new instance of the plugin to be created and therefore a new domain as well, but that is all undocumented, and could be 100% wrong or subject to change.

Here is an example from the test method:
![image](https://user-images.githubusercontent.com/9728423/212563350-7bc954c3-44be-4c8a-8521-91529cc50748.png)
