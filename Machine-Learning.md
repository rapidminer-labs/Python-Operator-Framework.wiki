
This part of the framework utilizes two Operators
* ## Create Learner Object

 This operators allows you to provide the required Python Scripts and definition of parameters you would like the end users to have access to. The following files are required. 

 **Model train Script:** This script focuses on using Python Code to train a model and also display it. 

 **Model apply Script:** This script focuses on applying a previously-build model on a new data set. 

 **Parameters File:** This XML file provides parameters that are exposed to the user during training of the model. Parameters that the user can control to influence the model training are automatically shown to user in the RapidMiner parameter Panel for Operator.

 ### Details of Train Script : This python file must have one function with following signature
~~~
def rm_main(params,data)  
    params_dict = dict(zip(params.key,params.value)) 
    #your python code goes here
    return model,modelview_html 
~~~
The parameters that are set by the user are automatically provided in the first variable of the rm_main function. It is recommended to convert it to dictionary for ease of use later as shown in code sample above. Please note the dictionary will be holding the values as string,so you will need to type cast it appropriately to ensure correctness (see sample below). The name of the key corresponds to the key used in the parameter XML.

e.g code below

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

* ## Build Python Model

### Create Learner Object
### Build Python Model

