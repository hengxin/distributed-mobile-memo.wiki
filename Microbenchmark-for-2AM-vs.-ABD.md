# Microbenchmark for 2AM vs. ABD

## Read Latency

### rate = 5
- [ ] replica = 2
- [ ] replica = 3
- [ ] replica = 4
- [ ] replica = 5
  - [ ] atomicity (#W = 450,000)
    - [ ] Running: Start@2016-04-07 22:00 ;End@2016-04-08 ???
    - [ ] Quantifying: 
  - [ ] 2-atomicity (#W = 250,000)
    - [ ] `Running`: Start@2016-04-08 11:30 ;End@2016-04-0 ???
    - [ ] Quantifying: 

### rate = 10
- [ ] replica = 2
- [ ] replica = 3
- [ ] replica = 4
- [ ] replica = 5
  - [ ] atomicity (#W = )
    - [ ] Running: Start@2016-04-0 ;End@2016-04-0
    - [ ] Quantifying: 
  - [ ] 2-atomicity (#W = )
    - [ ] Running: Start@2016-04-0 ;End@2016-04-0
    - [ ] Quantifying: 

### rate = 50
- [ ] replica = 2
- [ ] replica = 3
- [ ] replica = 4
- [ ] replica = 5
  - [ ] atomicity (#W = 450,000)
    - [ ] Running: Start@2016-04-0 ;End@2016-04-0
    - [ ] Quantifying: 
  - [ ] 2-atomicity (#W = )
    - [ ] Running: Start@2016-04-0 ;End@2016-04-0
    - [ ] Quantifying: 

## Atomicity Violations