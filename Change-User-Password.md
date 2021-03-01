# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/auth/users/set_password/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Body
| Name | Required | Description | Example |
| ---- | -------- | ----------- | ------- |
| new_password | required | any characters | "good_password" |
| re_new_password | required | any characters | "good_password" |
| current_password | required | any characters| "bad_password" |


## Example Request 

```shell
response = requests.post('https://group-six-prod.colab.duke.edu/auth/users/set_password', 
                         headers={'Authorization':'Token SECRET_TOKEN'},
                         data={'new_password':'good_password', 're_new_password':'good_password', 'current_password':'bad_password'}
)
```

## Example Response
200 status code