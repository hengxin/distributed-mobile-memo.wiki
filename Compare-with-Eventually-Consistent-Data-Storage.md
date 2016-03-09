## Methodology

## Eventually Consistent Data Storage

We implement the classic `R + W < N` protocol for eventually consistent data storage.
Given `N`, `R` and `W` are chosen as follows:

- If `N` is even, `R = N / 2 - 1; W = N / 2`.
- If `N` is odd, `R = W = (N - 1) / 2`.

(Note: In Java, we have `W = N / 2; R = N - 1 - W;`, regardless of parity of `N`).

## Benchmark for Comparison

## Experimental Results