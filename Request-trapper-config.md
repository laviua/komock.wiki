````
httpServers:
  -
    name: trap-server
    port: 8080
    minThreads: 10
    maxThreads: 20
    idleTimeout: 60000
    routes:
      -
        httpMethod: GET
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
      -
        httpMethod: POST
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
      -
        httpMethod: PUT
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
      -
        httpMethod: PATCH
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
      -
        httpMethod: DELETE
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
````