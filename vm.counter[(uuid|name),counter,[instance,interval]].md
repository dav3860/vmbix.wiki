Returns a VMWare Performance Manager counter value for a VM.
- The counter name can be found using the method `vm.counter.list[(uuid|name)]`
- The counter instance can be found using the method `vm.counter.discovery[(uuid|name),counter,[interval]]`
- The interval parameter defines the how much data will be collected (in seconds).

Sample usage :
```
vm.counter[VM01,cpu.ready.summation,,300]
1135
```