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
- [ ] 3 + 3 > 5 (atomicity) (#W = 450,000)
  - [ ] `Running`: Start@2016-03-29 10:00, Done@2016-03-???
  - [ ] Quantifying: Start@2016-03 , Done@2016-03-
- [x] 3 + 3 > 5 (2-atomicity) (#W = 205,000)
  - [x] Running: Start@2016-03-23 22:30, Done@2016-03-24 12:00
  - [x] Quantifying: Start@2016-03-24 20:30, Done@2016-03-25 23:30
- [x] 3 + 2 = 5 (#W = ?)
  - [x] Running: Done@2016-03-21 22:30; 
  - [x] Quantifying: Start@2016-03-21 23:00, Done@2016-03-22 08:00
- [x] 2 + 3 = 5
  - [x] Running&Quantifying: End@2016-03-20
- [x] 2 + 2 < 5
  - [x] Running&Quantifying: End@2016-03-21 12:00
- [x] 1 + 2 < 5
  - [x] Running: Start@2016-03-23 10:00; End@2016-03-23 20:00
  - [x] Quantifying: Start@2016-03-23 22:30; End@2016-03-24 08:30 
- [x] 1 + 3 < 5
  - [x] Running: Start@2016-03-22 22:00; End@2016-03-23 09:00
  - [x] Quantifying: Quantifying2Atomicity: Start@2016-03-23 10:00; End@2016-03-23 12:00；QuantifyingRWN: Start@2016-03-24 10:00; End@2016-03-24 18:00.
- [x] 1 + 4 = 5
  - [x] Running: Start@2016-03-24 17:30; End@2016-03-25 10:00
  - [x] Quantifying: Start@2016-03-25 10:00; End@2016-03-26 19:00

Replication factor = 3:
- [ ] 2 + 2 > 3 (atomicity) (#W = 450,000)
  - [x] Running: Start@2016-03-28 10:30; End@2016-03-28 22:00
  - [ ] `Quantifying`: Start@2016-03-29 20:00; End@2016-03-???
- [x] 2 + 2 > 3 (2-atomicity)
  - [x] Running: Start@2016-03-26 18:00; End@2016-03-27 00:00
  - [x] Quantifying: Start@2016-03-27 10:30; End@2016-03-27 11:20
- [x] 2 + 1 = 3 (#W = 300,000)
  - [x] Running: Start@2016-03-27 10:30; End@2016-03-27 19:00
  - [x] Quantifying: Start@2016-03-27 21:00; End@2016-03-27 23:30
- [x] 1 + 2 = 3
  - [x] Running: Start@2016-03-27 23:00; End@2016-03-28 09:00
  - [x] Quantifying: Start@2016-03-28 10:30; End@2016-03-28 12:30
- [x] 1 + 1 < 3
  - [x] Running: Start@2016-03-28 22:30; End@2016-03-29 09:00
  - [x] Quantifying: Start@2016-03-29 10:00; End@2016-03-29 12:00

## Experimental Results

### Data fitness
staleness level = counts, proportion