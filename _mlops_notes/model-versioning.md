Version: MAJOR.MINOR.PIPELINE
- MAJOR: Incompatibility in data or target variable
- MINOR: Model performance is improved
- PIPELINE: Pipeline of model training is changed

## What is model lineage?

- Model lineage is a set of relationships among the artifacts that resulted in the trained model.
- Example of Artifacts are: Code, Data, Config, Model
- ML orchestration frameworks may store operations and data artifacts to recreate model
	- Note: Post-training artifacts (like trained model) are usually not a part of model lineage

