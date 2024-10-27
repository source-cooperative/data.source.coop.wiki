## Source Cooperative Data Proxy

The [Source Cooperative Data Proxy](https://data.source.coop) (commonly referred here as simply "the data proxy") is an S3 compatible API which proxies requests to the [Source Cooperative](https://source.coop) network of repositories. The network of repositories hosted on Source Cooperative can have their underlying storage be backed by Object Stores from various cloud object storage providers (currently only AWS S3 and Azure Blob Storage). 

The data proxy does the following:
1. [Authenticates Requests](https://github.com/source-cooperative/data.source.coop/wiki/Authentication)
2. Routes Requests
3. Authorizes Requests
4. Translates Requests from S3
5. Forwards Requests
6. Translates Responses to S3
7. And Finally, Returns S3 Responses.