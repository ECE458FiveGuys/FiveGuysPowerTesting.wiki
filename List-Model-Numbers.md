# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/models/model_numbers/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Parameters
| Name | Description | Required | Example |
| ---- |  ---------- | -------- | ------- |
| vendor | vendor whose model numbers are requested | Required | "AMETEK" |

## Example Request 

```python
response = requests.get('https://group-six-prod.colab.duke.edu/api/models/model_numbers/', 
                        headers={'Authorization':'Token SECRET_TOKEN'}, 
                        params={'vendor': 'AMETEK'})
```

## Example Response
```JSON
[
    "AS0104",
    "BURST NX8",
    "DITO",
    "IMN2",
    "VCS 500N10"
]
```