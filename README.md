# Qwen4-35B-A3B FP8 on OpenShift AI (vLLM, KServe RawDeployment)

Target: namespace `neuralseek`, 1x NVIDIA L40S. vLLM downloads the model from Hugging Face into a PVC (Option B; no modelcar yet).

## Apply (in order)

```sh
git clone https://github.com/rreedtd/oc-test.git && cd oc-test
oc apply -f qwen4-model-cache-pvc.yaml
oc apply -f vllm-qwen4-servingruntime.yaml
oc apply -f qwen4-35b-a3b-fp8-inferenceservice.yaml
```

Optional HF token (the runtime marks it optional):

```sh
oc -n neuralseek create secret generic hf-token --from-literal=token=hf_xxx
```

## Watch

```sh
oc -n neuralseek get pvc,isvc,pods
oc -n neuralseek logs -f deploy/qwen4-35b-a3b-fp8-predictor
```

First start downloads ~60 GB; the startup probe allows 60 minutes. Look for the "GPU KV cache size" line. On startup OOM, add `--enforce-eager`; if the NVFP4 KV kernel fails on SM89, switch to `--kv-cache-dtype=fp8`.

## Notes

- Pods need outbound access to huggingface.co and cdn-lfs.huggingface.co.
- `neuralseek` needs label `opendatahub.io/dashboard=true` to show in the OpenShift AI dashboard.
- Hardening later: pin image digest, `--revision`/`--code-revision`, and `nodeSelector: {nvidia.com/gpu.product: NVIDIA-L40S}` on mixed-GPU clusters.
