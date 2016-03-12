## Methodology

## Eventually Consistent Data Storage

### The R + W <= N (RWN) protocol
We implement the classic `R + W <= N` protocol for eventually consistent data storage.

### The anti-entropy mechanism
In our RWN protocol each write operation sends its value (associated with a version) to all N replicas, which will eventually receive it. This effectively simulates the anti-entropy mechanism employed by, for instance, Amazon's Dynamo.

## Benchmark for Comparison

### Workload

### Tuning of R + W <= N

## Experimental Results

### Data fitness
staleness level = counts, proportion