## Methodology

## Eventually Consistent Data Storage

### The R + W <= N (RWN) protocol
We implement the classic `R + W <= N` protocol for eventually consistent data storage.

### The anti-entropy mechanism
In our RWN protocol each write operation sends its value (associated with a version) to all N replicas, which will eventually receive it. Thus we do not need additional anti-entropy mechanisms such as gossip [] or read repair [].

## Benchmark for Comparison

### Workload
Each reader issues 200,000 read operations at a Poisson rate `\lambda = 50`. The latency variance is set to 10 ms. 

### Tuning of R + W <= N
We tune the configurations of R + W <= N as follows: 
- [x] 3 + 2 = 5, 2016-03-21 22:30 running done; quantifying ...
- [x] 2 + 3 = 5, End: 2016-03-20
- [x] 2 + 2 < 5, End: 2016-03-21 12:00
- [ ] 1 + 2 < 5, 
- [ ] 1 + 3 < 5, Start: 2016-30-21 23:00; running
- [ ] 2 + 1 = 3, 
- [ ] 1 + 2 = 3, and 
- [ ] 1 + 1 < 3.

## Experimental Results

### Data fitness
staleness level = counts, proportion