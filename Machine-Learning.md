
This part of the framework utilizes two Operators
* ## Create Learner Object

 This operators allows you to provide the required Python Scripts and definition of parameters you would like the end users to have access to. The following files are required. 

 **Model train Script:** This script focuses on using Python Code to train a model and also display it. 

 **Model apply Script:** This script focuses on applying a previously-build model on a new data set. 

 **Parameters File:** This XML file provides parameters that are exposed to the user during training of the model. Parameters that the user can control to influence the model training are automatically shown to user in the RapidMiner parameter Panel for "Build Python Model" Operator.

The output of this operator is an IOObject that can be saved and shared via RapidMiner repository. It can be then used by any RapidMiner user with this extension framework to train new Models.
 ### Details of Train Script : This python file must have one function with following signature
~~~
def rm_main(params,data)  
	params_dict = process_params(params)
	#your python training code goes here
	#The first output is the model object that will be necessary to apply the model on any new data set.
	#The second output is a HTML String that can be utilized the display the model as the user would like.
	return model,modelview_html 
	
	
def process_params(params):
	params_dict = dict(zip(params.key,params.value))
	#replace string None with KeyWord None
	for key,value in params_dict.items():
		if value == 'None':
			params_dict[key] = None
	return params_dict

def separate_features_labels(data):
	"""
	Using the RapidMiner attribute metadata, separates features and labels in the DataFrame passed as argument.
	Parameters
	----------
	data : pd.DataFrame
		Dataset.
	Returns
	-------
	features
		pd.DataFrame with features to train the SGD classifier on.
	labels
		pd.DataFrame with labels to pass to the SGD classifier during training.
	"""

	for name in data.columns.values:
		attribute_type, attribute_role = data.rm_metadata[name]
		if attribute_role == 'label':
			labels = data[name]
	features = data.drop(labels.name, axis=1)
	return features, labels

~~~
The parameters that are set by the user are automatically provided in the first variable of the rm_main function. It is recommended to convert it to dictionary for ease of use later as shown in code sample above. Please note the dictionary will be holding the values as string,so you will need to type cast it appropriately to ensure correctness (see sample below). The name of the key corresponds to the key used in the parameter XML.

e.g code below to learn using SGDClassifier

~~~
clf = linear_model.SGDClassifier(loss=params_dict['loss'], penalty=params_dict['penalty'], alpha=float(params_dict['alpha']),
									l1_ratio=float(params_dict['l1_ratio']), fit_intercept=bool(params_dict['fit_intercept']),
									max_iter=int(params_dict['max_iter']), shuffle=bool(params_dict['shuffle']), verbose=int(params_dict['verbose']),
									epsilon=float(params_dict['epsilon']), random_state=1,
									learning_rate=params_dict['learning_rate'], eta0=float(params_dict['eta0']),
									power_t=float(params_dict['power_t']), class_weight=str(params_dict['class_weight']), warm_start=bool(params_dict['warm_start']),
									average=bool(params_dict['average']))
~~~	




 ### Details of Apply Script :
 ### Details of Parameters File : 
	Review this section for details 
	
	6. [Parameters XML Help](https://github.com/rapidminer-labs/Python-Operator-Framework-/wiki/Parameters-XML-Help) 
	
	
* ## Build Python Model

### Create Learner Object
### Build Python Model

This Operator allows the user to take a Python Learner Object and train a machine learning model on any ExampleSet(data). This operator takes the IOObject created by "Create Learner Object" and a training data set and delivers a Model object. The Model can then be applied on any new data using the standard RapidMiner "Apply Model " operator.

The parameter panel of this operator shows parameters made available to control the training process of the operator. 
