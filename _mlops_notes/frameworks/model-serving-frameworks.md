There are 4 popular serving frameworks available:
- [TensorFlow Serving](tensorflow-serving.md) - Mostly by Google
- [Triton Inference Server](triton-inference-server-nvidia) - Mostly by Nvidia
- [TorchServe](torch-serve) - Mostly by AWS and Facebook, open source
- [KServe](kubeflow-serving) - Kubeflow community

Features of a serving frameworks:
- Batch Inference vs Real-time Inference
- API endpoints: REST or gRPC
- Input handlers: Many frameworks have default input handlers for popular tasks such as Image classification, Object detection, Text classification, Image segmentation, etc.
- Multi-model serving: Multiple models can be served by the same API, could be different version of the same model, or different models. This helps with:
	- A/B testing (in case of different versions)
	- Increase hardware utilization
