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
response = requests.get(
'https://group-six-prod.colab.duke.edu/api/models/4', 
headers={'Authorization':'Token SECRET_TOKEN'},
)
```

## Example Response
```JSON
{
    "pk": 4,
    "vendor": "Fluke",
    "model_number": "6003A",
    "description": "Three Phase Electrical Power Calibrator",
    "comment": "superior accuracy and performance of three independent phases in one instrument",
    "calibration_frequency": "23 00:00:00",
    "instruments": [
        {
            "pk": 166,
            "serial_number": "TULMNNTWWMMB"
        },
        {
            "pk": 167,
            "serial_number": "LIGEPAOGUHUE"
        },
    ],
}
```