```
consulAgents:
    -
      enabled: false #default false
      consulHost: 127.0.0.1 #default localhost
      consulPort: 8500 #default 8500
      daemon: false #default false
      services:
        -
          enabled: true #default true
          serviceId: customer-data-service #default consulService
          serviceName: customer-data-service #default consulServiceName
          servicePort: 8081 #default 8080
          serviceAddress: 127.0.0.1 #default 127.0.0.1
          checkInterval: 30s #default 30s
          checkTimeout: 30s #default 30s
          tcp: #default null
          http: #default null
          script: #default null
```