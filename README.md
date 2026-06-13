# eks-vllm-serving

> Helm chart for production-grade vLLM inference on EKS — multi-model, multi-GPU, with token-based auth and OpenAI-compatible API.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Features

- OpenAI-compatible `/v1/chat/completions` and `/v1/completions` endpoints
- Supports any HuggingFace model (Llama 3, Mistral, Qwen, Gemma, etc.)
- Tensor parallelism across multiple GPUs
- Token-based auth via API key header
- Prometheus metrics scraping (`/metrics`)
- Configurable S3 model cache

## Install

```bash
helm install vllm-serving ./helm/vllm \
  --namespace inference \
  --create-namespace \
  --set model.name=meta-llama/Meta-Llama-3.1-8B-Instruct \
  --set model.s3Bucket=my-model-cache \
  --set gpu.count=1 \
  --set auth.apiKey=your-secret-key
```

## Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `model.name` | `meta-llama/Meta-Llama-3.1-8B-Instruct` | HuggingFace model ID |
| `model.s3Bucket` | `""` | S3 bucket for model cache |
| `model.maxLen` | `8192` | Max context length |
| `gpu.count` | `1` | GPUs per replica |
| `gpu.memoryUtilization` | `0.90` | Fraction of GPU VRAM to use |
| `autoscaling.enabled` | `true` | Enable KEDA autoscaling |
| `autoscaling.minReplicas` | `0` | Minimum replicas (0 = scale to zero) |
| `autoscaling.maxReplicas` | `10` | Maximum replicas |
| `auth.enabled` | `true` | Enable API key auth |
| `service.type` | `ClusterIP` | Kubernetes service type |

## License

MIT — by [Goutham Annem](https://github.com/Goutham-Annem)
