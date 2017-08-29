```
consulAgents:
    -
      enabled: false
      consulHost: 127.0.0.1
      consulPort: 8500
      services:
        -
          serviceId: customer-data-service
          serviceName: customer-data-service
          servicePort: 8081
          serviceAddress: 127.0.0.1
          checkInterval: 30s
          checkTimeout: 30s
```