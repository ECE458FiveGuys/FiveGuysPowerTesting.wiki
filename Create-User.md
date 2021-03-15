# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/auth/users/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Body
| Name | Required | Description | Default Value | Example |
| ---- | -------- | ----------- | ------------- | ------- |
| username | required | login id | | "test" |
| name | required | display name | | "TEST" |
| email | required | email | | "test@test.com" |
| password | required | login password | | "HardPassword" |
| is_active | optional | boolean account is active | True | "True" |
| groups | optional | permission group | "unprivileged" | "administrator" |

## Example Request 

```shell
response = requests.post('https://group-six-prod.colab.duke.edu/api/models/', 
                         headers={'Authorization':'Token SECRET_TOKEN'},
                         data={"username":"TEST","name":"TEST_GROUP","email":"TEST@TEST.COM","password":"********","is_active":"True","groups":["instrument_management", "calibration"]}
)
```

## Example Response
```JSON
{
    "id": 9,
    "username": "TEST",
    "name": "TEST",
    "email": "TEST@TEST.COM",
    "is_active": true,
    "groups": [
        "instrument_management",
        "calibration"
    ]
}
```