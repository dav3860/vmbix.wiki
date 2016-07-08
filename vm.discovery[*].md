Returns a JSON-formatted array of virtual machines for use with Zabbix Low-Level Discovery, eg :

```
vm.discovery[*]
{
  "data": [
    {
      "{#VIRTUALMACHINE}": "VM01",
      "{#UUID}": "4214811c-1bab-f0fb-363b-9698a2dc607c"
    },
    {
      "{#VIRTUALMACHINE}": "VM02",
      "{#UUID}": "4214c939-18f1-2cd5-928a-67d83bc2f503"
    },
    {
      "{#VIRTUALMACHINE}": "VM03",
      "{#UUID}": "421400d1-12ec-6884-98a5-6bc18b8470c9"
    },
    {
      "{#VIRTUALMACHINE}": "VM04",
      "{#UUID}": "42142c09-58cd-4fcf-3ce7-8f2e9e20017f"
    }
  ]
}
```