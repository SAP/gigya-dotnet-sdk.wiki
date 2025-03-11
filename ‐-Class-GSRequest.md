## Description  

This class is used for sending a request to the Gigya Service.  

## Properties  

| Type  | Name  | Description |  
|:-----|:-----|:-----|  
| string  | APIDomain  | The domain of the data center to be used for making API calls. You may override the default domain of \us1.gigya.com\ and specify an alternative data center to be used. For example:\n\n\n\nAPIDomain=\<Data_Center>\\n\nIf you are not sure of your site's data center, see Finding Your Data Center. |  
| static bool  | EnableConnectionPooling  | This flag tells the SDK to try and reuse connections to the gigya servers, in order to lower the overheads associated with creating new connections, and to reduce latency. The d efault value is true . The drawback of long-lived connections is that they may become stale after a while, failing the next request sent on top of them. The SDK attempts to avoid that problem by purging old connections and re-issuing failed requests (just once). If, however, you encounter many failed requests to the Gigya API, you can try turning this feature off. |  
| static int  | MaxConcurrentConnections  | The maximum number of concurrent connections that can remain open to the Gigya servers, assuming EnableConnectionPooling flag was enabled (see above). The d efault value is 100. |  
| static bool  | BlockWhenConnectionsExhausted  | This property determines whether to block your thread when you attempt to send a new request while all connections are in use.\n\nThe default value is true, meaning the SDK will block your thread until a connection frees up. The drawback is that this adds a bit of overhead per request.\n\nIf you set this property to false, .Net will queue your requests (as of .Net 3.5).\n\nThe disadvantages of this option are that queued requests are delayed significantly (could even reach hours) and are stored in memory. If you send requests faster than the connections pool is able to handle, you risk running out of memory eventually. |  


## Constructors  




