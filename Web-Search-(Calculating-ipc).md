# Web-Search
Index size = 13GB

8 cores

IC Cluster Node 101
- threads pinned to physical cores (non HT)
## Instructions/Request
The following graphs calculate the instruction per request using two methods:
1. Using the formula (inst/req = inst/cycle * cycles/second * seconds/request)
We used average latency to get the estimate for seconds/request. 
2. Just calculating inst/requests. 

### Using the formula
[[images/web-search/ipc/formula.png|alt=ws]]

### Directly using number of instructions / total requests
[[images/web-search/ipc/direct.png|alt=ws]]

### x86

[data](data/web-search/x86.zip)

[[images/web-search/ipc/x86_plot.png|alt=ws]]

### ARM

[data](data/web-search/arm.zip)

[[images/web-search/ipc/arm_plot.png|alt=ws]]
