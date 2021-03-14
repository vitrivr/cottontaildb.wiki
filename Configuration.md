Configuration of Cottontail DB is done by means of a single configuration file. Have a look at `config.json` in the project directory to get an idea of how the file is structured. It's basically a JSON with several configuration objects, where each object holds multiple parameters.

Here you find a complete list of parameters that you can set:

| Object        | Parameter       | Required | Default | Description                                                                |
|:------------- |:----------------|:--------:|:-------:|:---------------------------------------------------------------------------|
| -             | root            | yes      | n/a     | Path to the data directory.                                                |
| -             | cli             | yes      | true    | Flag indicating if CLI should be started.                                  |
| -             | logConfig       | no       | n/a     | Path to a custom log4j2 configuration XML.                                 |
| mapdb         | enableMmap      | yes      | true    | If mmap should be used for MapDB storage. May cause problems on Windows.   |
| mapdb         | forceUnmap      | yes      | true    | If mmap files should be force unmapped . Only valid if enableMmap is true. |                       
| mapdb         | pageShift       | yes      | 22      | Size of a single Map DB page in terms of power of two (2^x).               |              
| mapdb         | lockTimeout     | yes      | 1000    | Amount of milliseconds to wait for a file lock.                            |
| server        | port            | yes      | 1865    | The port to use for the gRPC server.                                       |
| server        | keepAliveMs     | yes      | 500     | The number of milliseconds to keep gRPC server threads alive.              |                         
| server        | certFile        | no       | n/a     | The certificate file for TLS in gRPC communication.                        |              
| server        | privateKey      | no       | n/a     | The private key file for TLS in gRPC communication.                        |
| execution     | coreThreads     | yes      | #CPU/2  | The number of core threads for the main query execution thread pool.       |    
| execution     | maxThreads      | yes      | #CPU    | The maximum number of threads for the main query execution thread pool.    |                         
| execution     | keepAliveMs     | yes      | 1000    | The number of milliseconds to keep unused query execution threads alive.   |      
| execution     | queueSize       | yes      | 100     | The queue size for the query execution thread pool.                        |
| cache         | planCacheSize   | yes      | 100     | The size of the query plan cache.                                          |    
| cache         | insertCacheSize | yes      | 1000    | The size of the insert cache for batched inserts plan cache.               |                         