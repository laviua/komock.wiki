```
springConfig:
  enabled: true
  refreshPeriod: 10000
  sourceFolder: /somedirectory/configs/springconfig/
  profiles:
    - dev
    - qa
    - default
  httpServer:
    name: spring-config-server
    port: 8888
    host: 127.0.0.1
    ssl:
      enabled: true
      keyStoreLocation: mock_keystore.jks
      keyStorePassword: mockpassword
```
refreshPeriod: 0 - disable config watcher.