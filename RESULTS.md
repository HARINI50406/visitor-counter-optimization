# Performance Results

## Test Environment

- Input video: record_20250620_190324.mp4
- Total frames: 1502
- Video frame rate: 25.03 FPS
- Evaluation runs: 1 original and 1 optimized

## Performance Comparison

| Metric | Original | Optimized |
|---|---:|---:|
| Processing speed | 9.00 FPS | 24.41 FPS |
| Real-time factor | 0.36x | 0.98x |
| End-to-end time | 168.38 s | 62.31 s |
| Latency p50 | 5900.9 ms | 2273.6 ms |
| Latency p95 | 6811.8 ms | 2537.2 ms |
| Maximum latency | 8855.4 ms | 2655.0 ms |
| CPU time | 1257.2 s | 300.6 s |
| Average CPU cores | 7.47 | 4.82 |
| Average CPU load | 62.2% | 40.2% |
| Peak memory | 914 MB | 904 MB |

## Optimization

- Configured ONNX Runtime thread settings.
- Used sequential execution with controlled intra-op and inter-op threads.
- Configured OpenCV to use 4 threads.
- Reused the face detector ONNX session instead of creating it repeatedly.

## Results

- Processing speed improved by 2.71x.
- End-to-end processing time decreased from 168.38 seconds to 62.31 seconds.
- All 1502 frames were processed.
- All 6 original events matched the optimized output.
- Both versions detected 3 unique visitors.
- Every entry had a corresponding exit.
- Every event had its crop, database row, and log entry.
- Output validation passed.

## Additional Video Validation

A second video, record_20250620_190425.mp4, was also evaluated.

- Processing speed: 23.37 FPS.
- Unique visitors: 2.
- Events: 4.
- Output validation: PASS.

This second video was evaluated independently. Its events were not compared as matching events against the first video's baseline.

## Conclusion

The optimized pipeline achieved 2.71x higher processing speed on the baseline test video while preserving all baseline events and passing output consistency checks.
