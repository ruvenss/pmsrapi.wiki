Each micro service carries its own private map that indicates where other micro services are, and how to access them.

The map is under a key called "universe" in your json secrets configuration file.

### Example A
![](https://github.com/ruvenss/pmsrapi/blob/main/documentation/microservices%20universe.jpg?raw=true)

In this example the JSON code will be represented in the following way:

```json
{
    "universe": [
        {
            "name": "Micro Service A",
            "type": "CRUD",
            "ip": "192.168.0.20",
            "port": 8001
        },
        {
            "name": "Micro Service B",
            "type": "CRUD",
            "ip": "192.168.0.20",
            "port": 8002
        },
        {
            "name": "Micro Service C",
            "type": "WEATHER",
            "ip": "192.168.0.21",
            "port": 8001
        }
    ]
}
```

With the example above you can identify that 2 Micro services live in the same instance/container/server the only difference is that their local port is different. And only another micro service