CI/CD helps with robust deployment.
- Continuous Integration (CI):
	- Triggered when new code is pushed or committed
	- Build packages, container images, executables etc
	- Performs unit and integration tests for the components
	- Delivers the final packages to CD pipeline
- Continuous Delivery (CD):
	- Deploys new code and trained models to the target environment
	- Ensures compatibility of code and models with the target environment
	- Checks the prediction service performance of the model before deploying

Generally, CI-CD includes several steps:
- Automatic Data Analysis and Model analysis:
	- Data Analysis: Data distribution
	- Model analysis: 
- Commit source code and model to source repo
- CI: Build, test, & package pipeline components
- CD: Deploy production code to a production training pipeline --> Trained model
- Trained model is deployed to online serving environment.
- During serving, performance monitoring collects the performance metrics from live data.

![[mlops-cicd-infrastructure.png]]

Unit tests:
- Unit testing Code (standard SE practices)
- Unit testing Data
	- Test feature engineering logic
	- Test values (e.g. if scaled or normalized correctly)
	- Test format (e.g. correct types, not empty, in the right range, etc.)
- Unit testing Model performance (modeling code should be written in a modular way to be easily testable)
	- Test model methods (e.g. functions inside modeling code return correct shape and type)
		- Test to avoid invalid values (NaN, empty strings)
	- Test performance: make sure accuracy, error rates, auc_roc above performance baseline
		- Test to avoid inherent bias against some particular data slice (e.g. new users who has between 2 and 10 interactions)

Unit tests mock design:
- Mocking: creating mocks of datasets --> Should cover edge and corner cases
- Data Coverage: Should coverage same space with a smaller dataset.
- Code coverage: using coverage.py to test modeling code coverage

Infrastructure validation:
- Test compatibility between the model server binary and the model to be deployed
- Apply before starting CI/CD as part of model training or as part of CI/CD as last check before deployment to verify model with work with serving code
- 
