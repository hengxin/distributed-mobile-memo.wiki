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

*Note:* When R > W, the number of write operations issued should be increased.

We tune the configurations of R + W <= N as follows: 

Replication factor = 5:
- [ ] 3 + 3 > 5 (2-atomicity),
- [x] 3 + 2 = 5 (#W = ?), 
  - Running: Done@2016-03-21 22:30; 
  - Quantifying: Start@2016-03-21 23:00, Done@2016-03-22 08:00
- [x] 2 + 3 = 5, 
  - Running&Quantifying: End@2016-03-20
- [x] 2 + 2 < 5, 
  - Running&Quantifying: End@2016-03-21 12:00
- [ ] 1 + 2 < 5, 
  - Running: Start@2016-03-23 10:00; End@2016-03-23 ???
  - Quantifying: Start@2016-03-23 ???; End@2016-03-23 ???
- [x] 1 + 3 < 5, 
  - Running: Start@2016-03-22 22:00; End@2016-03-23 09:00
  - Quantifying: Start@2016-03-23 10:00; End@2016-03-23 19:00???

Replication factor = 3:
- [ ] 2 + 2 > 3 (2-atomicity),
- [ ] 2 + 1 = 3 (#W = ), 
- [ ] 1 + 2 = 3, and 
- [ ] 1 + 1 < 3.

## Experimental Results

### Data fitness
staleness level = counts, proportion