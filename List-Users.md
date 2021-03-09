# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/auth/users/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Parameters
| Name | Description | Default Value | Example |
| ---- | ----------- | ------------- | ------- |
| ordering | defines sort order | | "-username" |
| filter | exact search on specified field | | "username=admin" |
| search | keyword search on all searchable fields | | "F" |

## Example Request 

```shell
response = requests.get(
'https://group-six-prod.colab.duke.edu/auth/users/', 
headers={'Authorization':'Token SECRET_TOKEN'}
)
```

## Example Response
```json
{
    "name": "Admin",
    "email": "admin@localhost",
    "is_active": true,
    "id": 1,
    "username": "admin",
    "is_staff": true
},
```