# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/models/:id>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Example Request 

```shell
response = requests.post('https://group-six-prod.colab.duke.edu/api/import-models/', headers={'Authorization':'Token SECRET_TOKEN'}, data={"file" : <CSV file object>)
```

## Example Response
```JSON

```

Response intentionally left blank. Delete returns an HTML response status code 204 when successful, which has no body.