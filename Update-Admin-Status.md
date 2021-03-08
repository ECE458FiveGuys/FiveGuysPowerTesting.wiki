# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/auth/users/{pk}/update_admin_status/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Body
| Name | Required | Description | Example |
| ---- | -------- | ----------- | ------- |
| is_staff | required | boolean describing whether user is admin | True |


## Example Request 

```shell
response = requests.post('https://group-six-prod.colab.duke.edu/auth/users/15/update_admin_status/', 
                         headers={'Authorization':'Token SECRET_TOKEN'},
                         data={'is_staff':'True'}
)
```

## Example Response
{
    "name": "Admin",
    "email": "admin@localhost",
    "is_active": true,
    "id": 15,
    "username": "admin"
}