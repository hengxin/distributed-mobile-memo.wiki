# Contacting All, Waiting for Quorums

## Replica Factor = 3

- [ ] 2 + 2 > 3 (atomicity) (#W = 450,000)
  - [ ] `Running`: Start@2016-03-30 12:30; End@2016-03-???
  - [ ] Quantifying: Start@2016-03-; End@2016-03-

- [x] 1 + 2 = 3 (#W = 250,000)
  - [x] Running: Start@2016-03-29 13:00; End@2016-03-29 21:00
  - [x] Quantifying: Start@2016-03-29 22:00; End@2016-03-29 24:00

- [ ] 2 + 1 = 3
  - [ ] `Running`: Start@2016-03-31 10:00; End@2016-03-???
  - [ ] Quantifying: Start@2016-03-; End@2016-03

## Replica Factor = 5

Replication factor = 5:
- [ ] 3 + 3 > 5 (atomicity) (#W = 450,000)
  - [ ] Running: Start@2016-03-29 22:30, Done@2016-03-30 11:30
  - [ ] Quantifying: Start@2016-03-30 12:00, Done@2016-03-30 ???

- [ ] 3 + 2 = 5 (#W = 300,000)
  - [ ] Running: Start@2016-03-; End@2016-03-???
  - [ ] Quantifying: Start@2016-03-, Done@2016-03-

# Quorum System