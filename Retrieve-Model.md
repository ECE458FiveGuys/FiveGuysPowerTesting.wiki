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
response = requests.get('https://group-six-prod.colab.duke.edu/api/models/4', headers={'Authorization':'Token SECRET_TOKEN'})
```

## Example Response
```JSON
{
    "pk": 4,
    "vendor": "Fluke",
    "model_number": "8508A",
    "description": "8.5 Digit Reference Multimeter",
    "comment": "The 8508A is an 8.5-digit resolution instrument designed specifically for metrologists. With superior accuracy and stability over a wide range of measurements, the 8508A is designed to serve as a versatile precision measurement tool for calibration laboratories that must meet increasingly stringent measurement uncertainty analysis requirements demanded by ISO 17025, as well as the need for increased productivity.",
    "calibration_frequency": "88 00:00:00",
    "model_categories": [
        {
            "pk": 2,
            "name": "ammeter"
        },
        {
            "pk": 1,
            "name": "multimeter"
        }
    ],
    "instruments": [
        {
            "pk": 2641,
            "serial_number": "HEQKMGJPAMTO"
        },
        {
            "pk": 2642,
            "serial_number": "EGPBIPHZZYZH"
        },
    ]
}
```