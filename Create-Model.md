# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/models/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Body
| Name | Required | Description | Default Value | Example |
| ---- | -------- | ----------- | ------------- | ------- |
| vendor | required | short, one-line string | | "Fluke" |
| model_number | required | short, one-line string | | "87V" |
| description | required | short, one-line string | | "Multimeter" |
| comment | optional | multi-line string | | "Retired model" |
| calibration_frequency | optional | integer number of days | | 120 |
| model_categories | optional | reference to existing model categories | | ["Multimeter", "Ammeter"] |
| calibration_mode | optional* | indicates supported calibration modes | "DEFAULT" | |
| approval_required | optional | | False | True |
| calibrator_categories | optional | model categories that can be used to calibrate instruments of this model | | ["Multimeter", "Ammeter"] |

*required for models with non-zero calibration frequencies.

### Calibration Mode Options
| Value |
| ----- |
| NOT_CALIBRATABLE |
| DEFAULT |
| LOAD_BANK |
| GUIDED_HARDWARE |
| CUSTOM |

## Example Request 

```shell
response = requests.post('https://group-six-prod.colab.duke.edu/api/models/', 
                         headers={'Authorization':'Token SECRET_TOKEN'},
                         data={'vendor':'Fluke','model_number':'87V','description':'Voltmeter','calibration_frequency':'120','calibration_mode':'GUIDED_HARDWARE'}
)
```

## Example Response
```json
{
    "pk": 68,
    "vendor": "Fluke",
    "model_number": "91V",
    "description": "Voltmeter",
    "calibration_frequency": "90 00:00:00",
    "model_categories": []
}
```