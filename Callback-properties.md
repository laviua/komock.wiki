        callback:
          enabled: true
          httpMethod: POST
          url: http://127.0.0.1:8084/callbacks_request
          requestHeaders: {"X-HEADER1" : "X-HEADER1-VALUE", "X-HEADER2" : "X-HEADER2-VALUE"}
          requestBody: "{yo}"

    connectTimeout: 250000 #(optional default value)
    connectionRequestTimeout: 30000 #(optional default value)
    socketTimeout: 25000 #(optional default value)