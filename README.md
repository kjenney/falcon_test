# falcon_test

Testing Falcon-H1R-7B on Apple Silicon

## Getting Started

1. Make sure that vllm-metal is installed
2. Start VLLM in one session:

```
vllm serve tiiuae/Falcon-H1R-7B     --tensor-parallel-size 1     --data-parallel-size 1     --reasoning-parser deepseek_r1     --gpu-memory-utilization 0.95     --max-model-len 4096     --max-num-batched-tokens 4096     --max-num-seqs 256     --enable-chunked-prefill     --disable-log-requests
```

In a separate session:

3. Create virtual environment `python3.12 -m venv .venv`
4. Initialize virtual environment `source .venv/bin/activate`
3. Run `python test.py`