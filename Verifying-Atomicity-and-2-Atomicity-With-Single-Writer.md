# Verifying Atomicity with Single Writer

## Data Structures

### Operations
Each operation is a tuple of Type, Key, Version, Value, Start-time, and Finish-time.
Type: WRITE (0) or READ (1)
Key: 
Version: unique for each write operation
Value:
Start-time: starting time of the operation interval
Finish-time: finishing time of the operation interval

### intervals
A data structure to organize a set of intervals such that
* iterate over the set of intervals in the ascending order of their finishing time
* 

## Writing distinct values

### Atomicity verification

### 2-Atomicity verification

## Writing duplicate values