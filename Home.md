Welcome to the OOP_Ex3 wiki!
# Ex3 vs Ex2
## Time Comparison
after we finished to write all the algorithms, we compared the algorithms in both Ex3 and Ex2 performance wise. we tested both Ex3 and Ex2 for graphs that has 1000 nodes, 10000 nodes, 100000 nodes, such that each node has 20 out edges. the computer we used to measure the time is a Dell vostro, OS - Windows 10 Pro, CPU model - Intel(R) Core(TM) i7-1065G7 CPU @ 1.30GHz   1.50 GHz, RAM - 16 GB, ROM - 512 SSD. the results were the following:
### load function

Ex3 1000 graph - 80 ms
Ex2 1000 graph - 265 ms

Ex3 10000 graph - 534 ms
Ex2 10000 graph - 582 ms

Ex3 100000 graph - 6 sec 291 ms
Ex2 100000 graph - 3 sec 191 ms

### save function

Ex3 1000 graph - 211 ms
Ex2 1000 graph - 235 ms

Ex3 10000 graph - 2 sec 95 ms
Ex2 10000 graph - 645 ms

Ex3 100000 graph - 22 sec 713 ms
Ex2 100000 graph - 4 sec 262 ms

### shortest_path

Ex3 1000 graph - 172 ms
Ex2 1000 graph - 46 ms

Ex3 10000 graph - 10 sec 418 ms
Ex2 10000 graph - 210 ms

Ex3 100000 graph - took to long
Ex2 100000 graph - 4 sec 197 ms

### tsp

Ex3 1000 graph - 376 ms
Ex2 1000 graph - 74 ms

Ex3 10000 graph - 31 sec 750 ms
Ex2 10000 graph - 653 ms

Ex3 100000 graph - took to long
Ex2 100000 graph - 27 sec 774 ms

### center_point

Ex3 1000 graph - 1 min 49 sec ms
Ex2 1000 graph - 2 sec 576 ms

Ex3 10000 graph - took to long
Ex2 10000 graph - took to long

Ex3 100000 graph - took to long
Ex2 100000 graph - took to long


