# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/instruments/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | Yes |

## Parameters
| Name | Description | Default Value | Example |
| ---- |  ----------- | ------------- | ------- |
| page | page number | 1 | "5" |
| ordering | defines sort order | | "-serial_number" |
| filter | exact search on specified field | | "serial_number=5678" |
| search | keyword search on all searchable fields | | "F" |
| search_field | limits search to specified field | | "serial_number" |

### Fields
| Name | SOF | Value |
| ---- | --- | ----- |
| Vendor | SOF |`model__vendor` |
| Model Number | SOF |`model__model_number` |
| Short Description | SOF | `model__description` |
| Model Category | SF | `model__model_categories__name` |
| Serial Number | SOF | `serial_number` |
| Asset Tag Number | SOF | `asset_tag_number` |
| Instrument Category | SF | `instrument_categories__name` |
| Most Recent Calibration Date | SOF | `most_recent_calibration_date` |
| Calibration Expiration Date | SOF | `calibration_expiration_date` |

## Example Request 

```shell
response = requests.get(
'https://group-six-prod.colab.duke.edu/api/instruments/', 
headers={'Authorization':'Token SECRET_TOKEN'},
params={'model__vendor': 'Fluke'}
)
```

## Example Response
