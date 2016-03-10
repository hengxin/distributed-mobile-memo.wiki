## Methodology

## Eventually Consistent Data Storage

We implement the classic `R + W < N` protocol for eventually consistent data storage.
Given `N`, `R` and `W` are chosen as W = \lfloor N / 2 \rfloor and R = N - 1 - W.
(Note: In Java, it is `W = N / 2; R = N - 1 - W;`).

## Benchmark for Comparison

## Experimental Results