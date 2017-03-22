
## CoAP Client

```
-- Configure the ESP as a station (client)
wifi.setmode(wifi.STATION)  
wifi.sta.config("EZSTAY", "25559333")  
wifi.sta.autoconnect(1)
-- Print IP address
ip = wifi.sta.getip()  
print(ip)
-- Create a CoAP client
cc = coap.Client()
-- Make a POST request
uri="coap://172.20.10.4:3000/object/123123123/send"
tmr.alarm(0, 3000, 1, function() 
    buf = 
          "{" ..
          "\"quality\":" ..
          adc.read(0) ..
          "}"
    
    cc:post(uri, buf)
    print(buf)
end)
```

## HTTP Server

```
-- Create a server
-- and set 30s time out for a inactive client
sv = net.createServer(net.TCP, 30)

-- Server listen on 80
-- Print HTTP headers to console
sv:listen(80,function(c)  
    c:on("receive", function(conn, payload)
        print(payload)

        if (string.find(payload, "/1/quality") ~= nil) then
            buf = "HTTP/1.1 200 OK\n\n" ..
                  "{" ..
                  "\"quality\":" ..
                  adc.read(0) ..
                  "}"
            conn:send(buf)
        end
        
        conn:close()
    end)
end)
```