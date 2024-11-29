1. Go to Settings
2. Devices & Services
3. Click hikvision_next integration tile
4. Select Hikvison device
5. Hit DOWNLOAD DIAGNOSTICS button


![diagnostic_data](https://github.com/user-attachments/assets/0258d563-c297-4eb5-957f-f5d1eab4cedd)

## Privacy note

All sensitive data such as:
* MAC addresses
* IP
* serial number
* device id

are anonymised so they can be safely made public.

Details of anonymisation you can find here [diagnostics.py](https://github.com/maciej-or/hikvision_next/blob/main/custom_components/hikvision_next/diagnostics.py#L20)

The diagnostic data is a JSON file that contains information about your Home Assistant installation, a list of installed integrations, and a `data` node. For debugging purposes, only the data node is required, you can remove the rest if you don't want to publish it.
