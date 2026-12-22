**Definition:** Serving a model is the process of making the trained model available to end user. We often do this by one of two ways: Provide a service (deploy the model on a server and expose the API) or Provide an app on-device (deploy the model directly on the edge device - Mobile ML).

**Inference process**: `Input data` --> `Interpreter` --> `Trained Model` --> (Interpreter-again) --> Output. The inference process take in the input data, preprocess them with an interpreter, and then feed it through the model. The prediction might need another layer of post-processing with the interpreter before sending the result to the user. As ML Engineers we have to consider the highlighted key components together to build a well-optimized process.

**Types of inference:** To understand the types of inference, it is best to put it in parity with training in the ML workflows. An easy high-level ML workflow is Training --> Inference. There are two types of training we often want to do:
- Offline training (aka batch learning or static learning): Model is trained on a set of static data, then be deployed on the production environment where it remain unchanged for a while until it is re-trained on an updated dataset.
- Online training (aka dynamic learning): Model is regularly being retrained as new data arrives as [[data streams]]. This is a typical design choice that allow systems that use time series data (e.g. sensors, stock) to accommodate the temporal effects in the ML model.
In comparison, inference also have two types:
- Batch prediction: Prediction on a somewhat static dataset, with high volume. In practice, batch prediction can be scheduled to run regularly (hourly, daily, monthly) for use cases where it is not critical to obtain real-time predictions as output.
- On-demand prediction: Prediction are generated in real time using the input data that's available at the time of the request. This is typically the case where there are important input features that only available in real-time (e.g. recent product views for a recommender system)

[[Optimizing online inference]] is the process of designing, developing, and configuring the inference system to optimize (maximize or minimize) a few metrics: Latency, Throughput, and Cost. In a production system, these metrics can often be at odds, so optimizing the system can become a balancing act of maintaining latency and throughput while minimizing cost and vice-versa. Luckily, there are some tactics to minimize the impact on the end user while we attempt to control costs.
- Production metrics:
	- Latency: The delay between a user's action and the response of the application, which is a whole process: sending data to server + retrieving any addition information needed (e.g. from a feature store) + performing inference using the model + returning the response. User-facing applications require low latency to maintain good user experience.
	- Throughput: The number of requests served per second. This become important, for example, when there's a peak-traffic event that increase the number of requests send from multiple clients to the inference server. A system with a fixed low throughput will need to put will need to put over-capacity request into a queue, waiting to be processed, thus increase the latency. Scaling(vertical or horizontal) is often the solution to increase throughput.
	- Cost: But, scaling needs more and better infrastructure, which will also cost more to run. Most prominent cost components in the [[Infrastructure for model serving]] are: CPUs, GPUs, feature caches, etc.
- Tactics to balance the trade-offs:
	- Sharing assets like GPU
	- Using multiple models to increase throughput
	- Optimizing the model (e.g. model pruning, model distillation)
