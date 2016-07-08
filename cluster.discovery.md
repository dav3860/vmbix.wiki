# cluster.discovery
Returns a JSON-formatted array of clusters for use with Zabbix Low-Level Discovery, eg :

```
{
  "data": [
    {
      "{#CLUSTER}": "CLUSTER1"
    },
    {
      "{#CLUSTER}": "CLUSTER2"
    },
    {
      "{#CLUSTER}": "CLUSTER3"
    }
  ]
}
```