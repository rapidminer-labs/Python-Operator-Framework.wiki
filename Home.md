Welcome to the Python-Operator-Framework - wiki!

This framework allows you to enrich RapidMiner's visual environment by introducing prepackaged functionality based of python packages and libraries. There are two core aspects to this
* Encapsulating Python functionality into reusable IOObjects, which can stored and shared in RapidMiner Repository.
* Using packaged python functionality to perform variety of functions broadly in following categories

Following is the group of functionality that can be created and used as part of this Framework.
1) Machine Learning
2) Read Data
3) Write Data
4) Transform Data

Python Experts wrap intended functionality using the "Create XXX" Operators and then anyone with this extension and working python environment will be able to utilize the functionality by simply dragging and dropping the operator in visual workflow.

an e.g Will be a user familiar with Python  creates an XGBoost Machine Learning IOObject using the "Create Python Learner" operator and shares it other RapidMiner users. Then other RapidMiner users can use the IOOBject and "Build Python Model" operator to use XGBoost in RapidMiner without having to write Python. They can utilize other RapidMiner functionality like Cross-Validation, Loops, Feature Selection, Optimization and other techniques on any of these Python Objects

Another example would be a Python developer may use "Create Python Read Data Object" to get data using Python Code from a third party source and everyone else this IOObject and operator "Get Data Using Python Object" to acquire data  without having to write Python Script just like any other RapidMiner Operator.