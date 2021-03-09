# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/auth/users/list/oauth/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Example Request 

```shell
response = requests.get(
'https://group-six-prod.colab.duke.edu/auth/users/list/oauth/', 
headers={'Authorization':'Token SECRET_TOKEN'}
)
```

## Example Response
```json
[
    {
        "name": "Tyler Bletsch",
        "email": "tkb13@duke.edu",
        "is_active": True,
        "id": 23,
        "username": "tkb13@duke.edu",
        "is_staff": false
    },
]
```