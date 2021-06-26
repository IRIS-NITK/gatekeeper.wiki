## Create a New Connection

***
### Request: `POST /connection`

Request body format: Application/json
```json
{
	"source_ip": "8.8.8.8",
	"forwarder_port": "23987",
	"destination_ip": "10.15.16.17",
	"destination_port": "7800",
	"expiry_period": "00:10:00"
}
```
***
### Response: `201 Created`
Sample Response:
```json
{
  "id": 1,
  "rule_protocol": "tcp",
  "active": false,
  "created_at": "2021-06-26T00:03:53.385409+05:30",
  "updated_at": "2021-06-26T00:04:44.592041+05:30",
  "renewal_count": 0,
  "source_ip": "8.8.8.8",
  "forwarder_port": "23987",
  "destination_ip": "10.15.16.17",
  "destination_port": "7800",
  "expiry_period": "00:10:00"
}
```
***