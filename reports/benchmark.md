# Benchmark de latence — german-credit, modèle v11

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.16

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 7.855 | 12.432 | 17.726 |
| onnx_python | 0.137 | 0.298 | 0.393 |
| onnx_batch_100 | 0.467 | 0.845 | 1.136 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x57.5
