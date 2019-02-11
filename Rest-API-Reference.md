# Rest API `under development`
The Infrastructure Abstraction is reachable on the Rest API on the follow options:

| Action | HTTP Method | Endpoint |
| --- | --- | --- |
| List existing VIMs | GET | `curl http://localhost:8082/api/ia/v1/vims` |
| Get specific VIM based on uuid | GET | `curl http://localhost:8082/api/ia/v1/vims/{vim_uuid}` |
| Add a new Compute VIM | POST | `curl -X POST -H "content-type:application/json"  http://localhost:8082/api/ia/v1/vims/{type} -d '{json_data}'` |
| Update specific VIM based on uuid | PATCH | `curl -X POST -H "content-type:application/json"  http://localhost:8082/api/ia/v1/vims/{type}/{vim_uuid} -d '{json_data}'` |
| Delete specific VIM based on uuid | DELETE | `curl -X DELETE http://localhost:8082/api/ia/v1/vims/{vim_uuid}` |

## Input Parameters Examples 
type:
* `heat`
* `k8s`

json_data for type `heat`:
```json
{
        "uuid": "1111-22222222-33333333-4444",     // optional
        "name": "MyOpenstackVIM", 
        "country": "Portugal",                     // optional
        "city": "Aveiro",                          // optional
        "endpoint": "172.31.2.1", 
        "username": "tango", 
        "password": "t4ng0", 
        "tenant": "5gtango",
        "domain": "Default",                       // optional
        "network_endpoint": "172.31.2.2",          // Use 'Mock' if empty
        "private_network_prefix": "192.168.0.0",
        "private_network_length": "16",
        "external_network_id": "3283ec5d-984e-46e7-8eac-312a79b878f1",
        "external_router_id": "eecdb2e2-bae8-443e-b96a-bc8871cf4ddc"
}
```

json_data for type `k8s`:
```json
{
        "uuid": "1111-22222222-33333333-5555",     // optional
        "name": "My K8s VIM", 
        "country": "Milky Way",                    // optional
        "city": "Random Galaxy",                  // optional
        "endpoint": "6.6.6.6", 
        "config": {...}

}
```

## Returned codes

Expected returned data for all the mentioned endpoint is:
* HTTP code 200 (Ok)
* HTTP code 201 (Created)
* HTTP code 400 (Bad Request)
* HTTP code 404 (Not Found)
* HTTP code 405 (Method Not Allowed)
* HTTP code 415 (Unsupported Media Type)