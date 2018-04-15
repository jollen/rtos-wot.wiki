# CoAP Server

```
#define URI     "coap://wot.city:8147/object/5550937980d51931b3000009/send"
```

# Test App

* https://wotcity.com/users/jollen/ui-d3js-gauge/#5550937980d51931b3000009

# Test IDs

* 55548dd35200c3917f000159
* 555ad9238a836a9a0200001b
* 555ad9e6c127c0ff02000005

# Lab

```
    /* clock tick type */
    portTickType xLastWakeTime;
```

```
            // Transmit
            xLastWakeTime = xTaskGetTickCount();
            ret = write(s, state->transaction->packet, state->transaction->packet_len);
            xLastWakeTime = xTaskGetTickCount() - xLastWakeTime;
```