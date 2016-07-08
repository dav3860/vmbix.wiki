Returns the VMWare Performance Manager counters available for an ESX host.

Sample usage :
```
esx.counter.list[myesx01.domain.local]
2 : cpu.usage.average : Utilisation in % (rate)
6 : cpu.usagemhz.average : Utilisation en MHz in MHz (rate)
11 : cpu.wait.summation : Attente in Milliseconde (delta)
12 : cpu.ready.summation : PrÃªt in Milliseconde (delta)
14 : cpu.used.summation : UtilisÃ© in Milliseconde (delta)
16 : mem.usage.average : Utilisation in % (absolute)
21 : mem.granted.average : AccordÃ©e in Ko (absolute)
25 : mem.active.average : Active in Ko (absolute)
29 : mem.shared.average : PartagÃ©e in Ko (absolute)
33 : mem.zero.average : ZÃ©ro in Ko (absolute)
37 : mem.unreserved.average : Non rÃ©servÃ©e in Ko (absolute)
41 : mem.swapused.average : Fichier dâÃ©change utilisÃ© in Ko (absolute)
49 : mem.sharedcommon.average : Commune partagÃ©e in Ko (absolute)
53 : mem.heap.average : Segment in Ko (absolute)
57 : mem.heapfree.average : Segment libre in Ko (absolute)
60 : mem.state.latest : Ãtat in Nombre (absolute)
70 : mem.swapin.average : Introduction en mÃ©moire in Ko (absolute)
[...]
```