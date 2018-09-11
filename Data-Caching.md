## Results for Running on a 64 Core ARM machine
The machine had 4 NUMA nodes and each time we ran the server and client in different NUMA nodes. The server was configured to run at 2.4 GHz.
![Full Graph](images/data-caching/full-graph.png)
## Results for Running on a 24 Core Intel machine (PARSA Cluster)
The machine had 2 NUMA nodes and each time we ran the server and client in different NUMA nodes. The server was configured to run at 2.5 GHz with the Intel turbo boost disabled.
![Full Graph](images/data-caching/x86.png)

Please note that the errors are normalized regarding the square root of RPS.
## Compared Results from the Two Architectures
Results from running on the x86 machine from PARSA cluster:
![Full Graph](images/data-caching/x86PARSA-arm-1-core.png)
Results from running on the x86 machine from IC cluster (Same with what used for [Web Search](https://github.com/parsa-epfl/cloudsuite-tuning/wiki/Web-Search-(Comparing-Instructions-Per-Request))):
![Full Graph](images/data-caching/x86IC-arm-1-core.png)
