Welcome to the status_check wiki!

진단 코드 

| ID | ICMP 상태 | FFProbe 상태     | Event Code         |
|-----|------------|-----------------|--------------------|
| 1   | OK         | OK              | OK                 |
| 2   | FAILED     | PORT_UNREACHABLE| DEVICE_DOWN        |
| 3   | OK         | PORT_UNREACHABLE| RTSP_PORT_FAIL     |
| 4   | OK (RTT≥200)| OK             | NETWORK_CONGESTION |
| 5   | OK (RTT≥200)| ERROR          | NETWORK_OVERLOAD   |
| 6   | OK         | TIMEOUT         | SESSION_OR_RTSP_TIMEOUT |
| 7   | OK         | ERROR           | STREAM_DATA_CORRUPT|
| 8   | UNDEFINED  | * or UNDEFINED  | UNDEFINED          |