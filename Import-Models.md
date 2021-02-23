# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/models/:id>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Body
| Name | Required | Description       |
| ---- | -------- | ------------------| 
| file | required | a csv file object |


## Example Request 

```shell
response = requests.post('https://group-six-prod.colab.duke.edu/api/import-models/', headers={'Authorization':'Token SECRET_TOKEN'}, data={"file" : <CSV file object>)
```

## Example Response (Success)
```JSON
[
    {
        "pk": 326,
        "vendor": "VEND",
        "model_number": "MODNUM",
        "description": "High Compliance Multi-Product Calibrator",
        "comment": "calibrates your analog and digital workload accurately and economically",
        "calibration_frequency": "41 00:00:00"
    }
]

```

### Example Response (Failure)
In the failed case, the response will be an error string. To see how to handle error cases, refer to the UI wiki's page on using the shared library