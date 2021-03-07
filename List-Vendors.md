# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/models/vendors/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Parameters
| Name | Required | Description | Example |
| ---- | -------- | ----------- | ------- |
| model_number | optional | model_number whose vendors are requested | "67M" |

## Example Request 

```python
response = requests.get('https://group-six-prod.colab.duke.edu/api/models/vendors/', headers={'Authorization':'Token SECRET_TOKEN'})
```

## Example Response
```JSON
[
    "AMETEK",
    "Fluke",
    "Keysight Technologies",
    "Teledyne Technologies",
]
```