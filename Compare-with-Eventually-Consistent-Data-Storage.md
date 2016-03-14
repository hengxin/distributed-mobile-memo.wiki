## Methodology

## Eventually Consistent Data Storage

### The R + W <= N (RWN) protocol
We implement the classic `R + W <= N` protocol for eventually consistent data storage.

### The anti-entropy mechanism
In our RWN protocol each write operation sends its value (associated with a version) to all N replicas, which will eventually receive it. Thus we do not need additional anti-entropy mechanisms such as gossip [] or read repair [].

## Benchmark for Comparison

### Workload

### Tuning of R + W <= N

## Experimental Results

### Data fitness
staleness level = counts, proportion