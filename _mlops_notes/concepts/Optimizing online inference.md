When the model complexity increases, the cost of serving also increases. In particular, there are costs for: Hardware acceleration (GPUs), model registry, maintenance burden. The challenge for ML Engineers is to balance complexity and cost. There are two metric types:
- Gating metrics: Metrics that must be satisfied, often relate to operational requirements or user experience requirements. Examples are: `Latency`, `Model size`, `GPU Load`
- Optimizing metrics: Metrics relating to model's predictive power: `Precision`, `Recall`, `MAP`

Optimizing process:
	`Define serving infrastructure` --> `Increase model complexity` --> `Improve predictive power` --> `Check with Gating metrics` --> `Accept/Adjust (if not satisfy, re-adjust one of the prior steps)`

Holistically, a serving flow will look somewhat like below

```mermaid
stateDiagram-v2
	Client --> Server: online (contextual) features
	Feature_store --> Server: pull identity features
	Model_registry --> Server: pull model file
	Server --> GPU
	GPU --> Server
	Server --> Client: Predictions
```

Feature store: Beside from hardware acceleration (GPU), one important part that contribute to latency is feature store. It should have very low latency, for that reason, it is usually in the form of a key-value database with in-memory cache (NoSQL databases). Examples are: Google Firestore, Amazon DynamoDB --> They are expensive, caching requirements are the the most important factor to cost.

Server deployment vs Edge deployment:
- Server deployment: Servers are in data center
	- Advantage: Can host large and complex models; Economy of scale --> can reduce costs
	- Disadvantage: Not suitable for low-latency application (e.g. self-driving cars)
- Edge deployment: Deploy on the device:
	- Advantage: Have the speed advantage of on-device prediction, 
	- Disadvantage: Suffer the computational limitation of the device (e.g. mobile phone)




