# API reference

## Resource URL
<https://group-six-prod.colab.duke.edu/api/models/>

## Resource Information
|  |  |
| --- | --- |
| Response Format | JSON |
| Requires Authentication? | No |

## Parameters
| Name | Required | Description | Default Value | Example |
| ---- | -------- | ----------- | ------------- | ------- |
| vendor | required | short, one-line string | | "Fluke" |
| model_number | required | short, one-line string | | "87V" |
| description | required | short, one-line string | | "Multimeter" |
| comment | optional | multi-line string | | "Retired model" |
| calibration_frequency | optional | integer number of days | | 120 |

## Example Request 

## Example Response