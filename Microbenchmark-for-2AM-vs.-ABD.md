# Microbenchmark for 2AM vs. ABD

## Read Latency

### rate = 5
- [x] replica = 2
  - [x] 2 + 2 `>` 2; atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-14 22:00; End@2016-04-15 09:30
    - [x] Re-Running: Start@2016-04-19 10:00; End@2016-04-19 21:00
    - [ ] Quantifying: 
  - [x] 2 + 2 `>` 2; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-14 10:30; End@2016-04-14 21:30
    - [x] Re-Running: Start@2016-04-17 12:00; End@2016-04-17 23:00
    - [ ] Quantifying: 
- [x] replica = 3
  - [x] 2 + 2 `>` 3; atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-12 22:30; End@2016-04-13 09:30
    - [ ] Quantifying: 
  - [x] 2 + 2 `>` 3; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-12 09:30; End@2016-04-12 20:30
    - [ ] Quantifying: 
- [x] replica = 4
  - [x] 3 + 3 `>` 4; atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-09 11:00; End@2016-04-09 23:00
    - [ ] Quantifying: 
  - [x] 3 + 3 `>` 4; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-08 23:30; End@2016-04-09 10:30
    - [ ] Quantifying: 
- [x] replica = 5
  - [x] 3 + 3 `>` 5; atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-15 12:00; End@2016-04-16 01:00 (one phone aborted; out of battery)
    - [x] `Re-Running`: Start@2016-04-16 23:00; End@2016-04-17 11:00
    - [ ] Quantifying: 
  - [x] 3 + 3 `>` 5; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-08 11:30; End@2016-04-08 23:00
    - [ ] Quantifying: 

### rate = 10
- [ ] replica = 2
- [ ] replica = 3
- [ ] replica = 4
  - [ ] 3 + 3 `>` 4; atomicity (#W = 450,000)
    - [ ] Running: Start@2016-04-; End@2016-04-
    - [ ] Quantifying: 
  - [x] 3 + 3 `>` 4; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-20 13:30; End@2016-04-20 21:30
    - [ ] Quantifying: 
- [ ] replica = 5
  - [ ] atomicity (#W = )
    - [ ] Running: Start@2016-04-0; End@2016-04-0
    - [ ] Quantifying: 
  - [ ] 2-atomicity (#W = )
    - [ ] Running: Start@2016-04-0; End@2016-04-0
    - [ ] Quantifying: 

### rate = 50
- [x] replica = 2
  - [x] 2 + 2 `>` 2; atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-13 21:30; End@2016-04-14 08:00
    - [x] Re-Running: Start@2016-04-18 21:30; End@2016-04-19 08:00
    - [ ] Quantifying: 
  - [x] 2 + 2 `>` 2; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-13 11:30; End@2016-04-13 21:00
    - [x] Re-Running: Start@2016-04-18 10:00; End@2016-04-18 18:30
    - [ ] Quantifying: 
- [x] replica = 3
  - [x] 2 + 2 `>` 3; atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-11 21:00; End@2016-04-12 06:30
    - [ ] Quantifying: 
  - [x] 2 + 2 `>` 3; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-11 10:00; End@2016-04-11 17:30
    - [ ] Quantifying: 
- [x] replica = 4
  - [x] 3 + 3 `>` 4; atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-09 23:00; End@2016-04-10 11:00
    - [ ] Quantifying: 
  - [x] 3 + 3 `>` 4; 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-10 15:00; End@2016-04-10 23:00
    - [ ] Quantifying: 
- [x] replica = 5
  - [x] atomicity (#W = 450,000)
    - [x] Running: Start@2016-04-19 22:30; End@2016-04-20 10:30
    - [ ] Quantifying: 
  - [x] 2-atomicity (#W = 250,000)
    - [x] Running: Start@2016-04-16 11:00; End@2016-04-16 19:30
    - [ ] Quantifying: 

## Atomicity Violations

### Replica factor = 5
- [x] d = 10
  - Re-Quantifying: Start@2016-04-26 14:00; End@2016-04-26 15:00
- [ ] `d = 20`
  - `Re-Quantifying`: Start@2016-04-16:00; End@2016-04- ???
- [ ] `d = 50`
  - Re-Quantifying: Start@2016-04-; End@2016-04-
- [ ] `d = 100`
  - Re-Quantifying: Start@2016-04-; End@2016-04-
- [ ] `d = 200`
  - Re-Quantifying: Start@2016-04-; End@2016-04-

### d = 50ms
- [ ] replica = 2
  - Re-Quantifying: Start@2016-04-; End@2016-04-
- [ ] replica = 3
  - Re-Quantifying: Start@2016-04-; End@2016-04-
- [ ] replica = 4
  - Re-Quantifying: Start@2016-04-; End@2016-04-
- [ ] replica = 5
  - Re-Quantifying: Start@2016-04-; End@2016-04-