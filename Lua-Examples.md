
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