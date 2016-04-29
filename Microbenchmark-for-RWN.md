# Contacting All, Waiting for Quorums

## Replica Factor = 2

- [ ] 2 + 2 > 2 (atomicity)
- [ ] 2 + 2 > 2 (2-atomicity)
- [ ] 2 + 1 > 2
- [ ] 1 + 2 > 2
- [ ] 1 + 1 = 2

## Replica Factor = 3

- [x] 2 + 2 > 3 (atomicity) (#W = 450,000)
  - [x] Running: Start@2016-04-06 22:30; End@2016-04-07 08:30
  - [x] Quantifying (Not Needed): Start@2016-04-0; End@2016-04-0

- [x] 2 + 2 > 3 (2-atomicity) (#W = 250,000)
  - [x] Running: Start@2016-04-07 10:00; End@2016-04-07 18:00
  - [x] Quantifying (ONI): Start@2016-04-08 09:30; End@2016-04-08 10:00

- [x] 1 + 2 = 3 (#W = 250,000)
  - [x] Running: Start@2016-03-29 13:00; End@2016-03-29 21:00
  - [x] Quantifying: Start@2016-03-29 22:00; End@2016-03-29 24:00
  - [x] (Re-)Running: Start@2016-04-27 10:00; End@2016-04-27 18:00
  - [x] (Re-)Quantifying: Start@2016-04-27 22:00; End@2016-04-27 23:30

- [x] 2 + 1 = 3
  - [x] Running: Start@2016-03-31 10:00; End@2016-03-31 18:00
  - [x] Quantifying: Start@2016-03-31 20:00; End@2016-03-31 22:00

- [x] 1 + 1 `<` 3 (#W = 250,000)
  - [x] Running: Start@2016-03-31 18:30; End@2016-04-01 02:00
  - [x] Quantifying: Start@2016-04-01 10:00; End@2016-04-01 12:00
  - [x] (Re-)Running: Start@2016-04-26 10:30; End@2016-04-26 18:00
  - [x] (Re-)Quantifying: Start@2016-04-26 19:00; End@2016-04-26 21:00
  - [x] (Re-)Running: Start@2016-04-28 10:00; End@2016-04-28 18:00
  - [x] (Re-)Quantifying: Start@2016-04-28 18:00; End@2016-04-28 20:00

## Replica Factor = 5

Replication factor = 5:
- [x] 3 + 3 > 5 (atomicity) (#W = 450,000)
  - [x] Running: Start@2016-04-05 10:30; End@2016-04-06 00:00
  - [x] Quantifying (Not Needed): Start@2016-04-0 ; End@2016-04-0 

- [x] 3 + 3 > 5 (2-atomicity) (#W = 250,000)
  - [x] Running: Start@2016-04-06 11:30; End@2016-04-06 21:30
  - [x] Quantifying (ONI): Start@2016-04-23 16:00; End@2016-04-23 19:00
  - [x] Quantifying (RWN): Start@2016-04-08 22:30; End@2016-04-09 05:30
  - [x] Re-Running: Start@2016-04-23 22:30; End@2016-04-24 07:30
  - [x] Re-Quantifying (ONI): Start@2016-04-24 10:30; End@2016-04-24 13:00
  - [x] Re-Running: Start@2016-04-27 22:00; End@2016-04-28 06:30
  - [x] Re-Quantifying (ONI): Start@2016-04-28 10:00; End@2016-04-28 12:00
  - [x] Re-Running: Start@2016-04-28 20:30; End@2016-04-29 05:00 
  - [ ] `Re-Quantifying (ONI)`: Start@2016-04-29 10:30; End@2016-04-29 ???

- [x] 3 + 2 = 5 (#W = 300,000)
  - [x] Running: Start@2016-04-04 22:00; End@2016-04-05 09:00
  - [x] Quantifying (RWN): Start@2016-04-06 21:00; End@2016-04-07 05:00
  - [x] (Re-)Running: Start@2016-04-25 11:00; End@2016-04-25 20:30
  - [ ] (Re-)Quantifying: Start@2016-04-26 ???; End@2016-04- ???

- [x] 2 + 3 = 5 (#W = 250,000)
  - [x] Running: Start@2016-04-01 14:30; End@2016-04-02 00:00
  - [x] Quantifying: Start@2016-04-02 12:00; End@2016-04-02 21:30
  - [x] (Re-)Running: Start@2016-04-25 22:30; End@2016-04-26 07:00
  - [ ] (Re-)Quantifying: Start@2016-04- ???; End@2016-04- ???

- [x] 2 + 2 `<` 5 (#W = 250,000)
  - [x] Running: Start@2016-04-02 11:30; End@2016-04-02 21:00
  - [x] Quantifying: Start@2016-04-02 22:30, End@2016-04-03 07:30 (not copied)

- [x] 1 + 4 = 5 (#W = 200,000)
  - [x] Running: Start@2016-04-02 23:00; End@2016-04-03 09:00
  - [x] Quantifying (RWN): Start@2016-04-05 10:00, End@2016-04-05 18:00
  - [x] Re-Running: Start@2016-04-24 20:00; End@2016-04-25 03:30
  - [x] Re-Quantifying: Start@2016-04-25 16:00; End@2016-04-26 00:30

- [x] 1 + 3 `<` 5 (#W = 210,000)
  - [x] Running: Start@2016-04-03 22:30; End@2016-04-04 09:00
  - [x] Quantifying: Start@2016-04-05 18:30; End@2016-04-06 02:30

- [x] 1 + 2 `<` 5 (#W = 210,000)
  - [x] Running: Start@2016-04-04 11:00; End@2016-04-04 20:00
  - [x] Quantifying (RWN): Start@2016-04-06 11:30; End@2016-04-06 20:00
  - [x] Re-Running: Start@2016-04-24 10:30; End@2016-04-24 17:00
  - [x] Re-Quantifying: Start@2016-04-24 20:00; End@2016-04-25 05:00

# Quorum System