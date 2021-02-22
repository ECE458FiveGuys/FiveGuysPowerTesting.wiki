# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/models/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Parameters
| Name | Description | Default Value | Example |
| ---- |  ----------- | ------------- | ------- |
| page | page number | 1 | "5" |
| ordering | defines sort order | | "-vendor" |
| filter | exact search on specified field | | "Fluke" |
| search | keyword search on all searchable fields | | "F" |
| search_field | limits search to specified field | | "vendor" |

### Fields
| Name | SOF | Value |
| ---- | --- | ----- |
| Vendor | SOF |`vendor` |
| Model Number | SOF |`model_number` |
| Short Description | SOF | `description` |
| Model Category | SF | `model_categories__name` |
| Calibration Frequency | O |`calibration_frequency` |

## Example Request 

```shell
response = requests.get(
'https://group-six-prod.colab.duke.edu/api/models/', 
headers={'Authorization':'Token SECRET_TOKEN'},
params={'vendor': 'Fluke'}
)
```

## Example Response
```JSON
{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "pk": 1,
            "vendor": "Fluke",
            "model_number": "87V",
            "description": "Multimeter with temperature probes",
            "comment": "Retired model, no warranty, replace with Fluke 101A when EOL",
            "calibration_frequency": "120 00:00:00"
        },
        {
            "pk": 2,
            "vendor": "Fluke",
            "model_number": "52120A",
            "description": "Transconductance Amplifier",
            "comment": "supplies dc current up to 100 amps and ac current up to 120 amps, at accuracies to 140 ppm. ",
            "calibration_frequency": "5 00:00:00"
        },
    ],
}
```