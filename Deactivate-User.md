# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/auth/users/{pk}/deactivate/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Example Request 

```shell
response = requests.post('https://group-six-prod.colab.duke.edu/auth/users/5/deactivate/', 
                         headers={'Authorization':'Token SECRET_TOKEN'}
)
```

## Example Response
```json
{
    "name": "Admin",
    "email": "admin@localhost",
    "is_active": false,
    "id": 15,
    "username": "admin"
}
```