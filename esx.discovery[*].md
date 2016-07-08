Returns a JSON-formatted array of ESX hosts for use with Zabbix Low-Level Discovery, eg :

```
{
  "data": [
    {
      "{#ESXHOST}": "esx01",
      "{#UUID}": "34333335-3234-435a-4338-33373643464e",
      "{#CLUSTER}": "DEV"
    },
    {
      "{#ESXHOST}": "esx02",
      "{#UUID}": "34333335-3234-435a-4337-323232583644",
      "{#CLUSTER}": "DEV"
    },
    {
      "{#ESXHOST}": "esx03",
      "{#UUID}": "39333835-3037-5a43-3230-333844514a43",
      "{#CLUSTER}": "DEV"
    }
  ]
}
```