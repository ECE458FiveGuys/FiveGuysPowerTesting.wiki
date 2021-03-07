# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/import-models/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |
| Requires Admin? | Yes |

## Headers
| Key | Value | 
| --- | ----- | 
| Content-Type | multipart/form-data; boundary=BOUNDARY |
| Content-Disposition | attachment; filename=FILENAME |

## Data
| Name | Required | Description       |
| ---- | -------- | ------------------| 
| file | required | a csv file object |

## Example Request 

```shell
response = requests.post(
'https://group-six-prod.colab.duke.edu/api/import-models/', 
headers={'Authorization': 'Token SECRET_TOKEN', 'Content-Disposition': 'attachment; filename=pre_models.csv', 'Content-Type': 'multipart/form-data; boundary=--asdfwedfa3rfg87'},
data={'file': 'C://Downloads/pre_models.csv'}
)
```

## Example Response (Success)
```JSON
[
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
]
```

## Example Response (Failure)
In the failed case, the response will be an error string. To see how to handle error cases, refer to the UI wiki's page on using the shared library