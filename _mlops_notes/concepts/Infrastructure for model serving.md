On Prem vs On Cloud:
- On Prem: 
	- You own the hardware, build and manage the infrastructure on your own. Then you can train and deploy on your hardware.
	- Are flexible to choose how model serving will work and what tool to use (TF-serving, KF-serving, etc.)
- On Cloud: 
	- You rent computing, memory, and storage from cloud provider, like AWS, Azure, GCP
	- Create VM and use open source pre-built server (same as on Prem) or use provided ML workflow (Sagemaker, AutoML)


## Model server
Let's take a look at the serving diagram again:
```mermaid
stateDiagram-v2
	Client --> Server: online (contextual) features
	Feature_store --> Server: pull identity features
	Model_registry --> Server: pull model file
	Server --> GPU
	GPU --> Server
	Server --> Client: Predictions
```
We can see that the model server does a lot of things:
- Receive online feature and pre-process it
- Retrieve identity feature from the Feature store
- Retrieve and load the model file from the Model registry
- Combine features and put them through the model weights
- Leverage GPU for acceleration where necessary
- Get the prediction, post-process, and return to the Client
In addition, it can also do:
- Manage multiple versions of the same models (for A/B testing)
- Instantiate and manage different models (so that GPU are not wasted)

Popular model server:
- TorchServe (PyTorch)
- KF Serving (Kubeflow)
- TensorFlow serving (TensorFlow)
- Triton Inference Server (Nvidia)

### Tensorflow serving

```mermaid
stateDiagram-v2
Client --> ServableHandle
Source[File_system] --> Loader[TF_Servable]
Loader[TF_Servable] --> DynamicManager[VersionPolicy]: Aspired versions
DynamicManager[VersionPolicy] --> ServableHandle
ServableHandle --> DynamicManager[VersionPolicy] 
```
Example of the workflow:
- The Source identify a new version of the Network in the File system
- The Source create a Loader with a pointer to the new weights on the disk
- The Loader notify the DynamicManager about the new version, who then apply Version Policy and decide to load the latest version
- The DynamicManager tells the Loader to load the new weights as a TF Servable on Memory
- The DynamicManager then can serve new requests with the new TF Servable
- Finally the Client send a new request, preprocessed by ServableHandle, to the DynamicManager
- DynamicManager serve the request with the latest version of TF Servable, send back to ServableHandle for post processing, and return to client

### TorchServe

```mermaid
stateDiagram-v2
Client --> OptionalBatching: Request for prediction
OptionalBatching --> InferenceEndpoint1
OptionalBatching --> InferenceEndpoint2
InferenceEndpoint1 --> Worker1[ModelHandler[TrainedModel]]
InferenceEndpoint2 --> Worker2[ModelHandler[TrainedModel]]
Worker1[ModelHandler[TrainedModel]] --> ModelStore
Worker2[ModelHandler[TrainedModel]] --> ModelStore
```

- Frontend:
	- OptionalBatching: Can batch recent requests to increase utilization
	- InferenceEndpoint: Represent different models
- Backend:
	- Multiple workers, each has a model handler which connect to a model weight
	- All model weights are loaded from a model store

TorchServe support request batching, Eager mode AND JIT mode