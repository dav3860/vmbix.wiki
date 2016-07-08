Returns a [VMWare Performance Manager]() counter value for an ESX host.
- The counter name can be found using the method `esx.counter.list[(uuid|name)]`
- The counter instance can be found using the method `esx.counter.discovery[(uuid|name),counter,[interval]]`
- The interval parameter defines the how much data will be collected (in seconds).

Sample usage :
```
esx.counter[esx01.domain.local,cpu.ready.summation,,300]
1135
```