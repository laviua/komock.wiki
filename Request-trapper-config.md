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
        logRequestTemplate: "\r\nUrl: ${url} \r\nBody: ${body} \r\nHeaders: ${headers}"
      -
        httpMethod: POST
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
        logRequestTemplate: "\r\nUrl: ${url} \r\nBody: ${body} \r\nHeaders: ${headers}"
      -
        httpMethod: PUT
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
        logRequestTemplate: "\r\nUrl: ${url} \r\nBody: ${body} \r\nHeaders: ${headers}"
      -
        httpMethod: PATCH
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
        logRequestTemplate: "\r\nUrl: ${url} \r\nBody: ${body} \r\nHeaders: ${headers}"
      -
        httpMethod: DELETE
        url: /*
        contentType: "application/json"
        responseBody: '{}'
        code: 200
        logRequest: true
        logRequestTemplate: "\r\nUrl: ${url} \r\nBody: ${body} \r\nHeaders: ${headers}"

````