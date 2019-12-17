
This part of the framework utilizes two Operators
* ##  1)Create Data Transform Object

 This operators allows you to provide the required Python Scripts and definition of parameters you would like the end users to have access to. The following files are required. 

 **Script:** This script focuses on using Python Code to transform the data. 

 
 **Parameters File:** This XML file provides parameters that are exposed to the user to control the script during transformation of data. Parameters are automatically shown to user in the RapidMiner parameter Panel for "Transform Data" Operator.

The output of this operator is an IOObject that can be saved and shared via RapidMiner repository. It can be then used by any RapidMiner user with this extension framework to transform data sets
 ### Details of  Script : This python file must have one rm_main function with following signature. The first variable provides the values of parameters and the operator can take multiple datasets and return multiple datasets
~~~
def rm_main(params,data1,data2....) 
	params_dict = process_params(params)
	#your python data transformation code goes here
	#	
	return XForm_data1,XForm_data2...
	
def process_params(params):
	params_dict = dict(zip(params.key,params.value))
	#replace string None with KeyWord None
	for key,value in params_dict.items():
		if value == 'None':
			params_dict[key] = None
	return params_dict


~~~
The parameters that are set by the user are automatically provided in the first variable of the rm_main function. It is recommended to convert it to dictionary for ease of use later as shown in code sample above. Please note the dictionary will be holding the values as string,so you will need to type cast it appropriately to ensure correctness (see sample below). The name of the key corresponds to the key used in the parameter XML.

### Details of Parameters File : 
Review this section for details 

  [Parameters XML Help](https://github.com/rapidminer-labs/Python-Operator-Framework-/wiki/Parameters-XML-Help)



* ##  2)Transform Data


This Operator allows the user to take a Python Transform IOObject and apply it on  compatible ExampleSet(data). This operator takes the IOObject created by "Create Data Transform Object" and  data set(s) and delivers one or more dataset. 

The parameter panel of this operator shows parameters made available to control the transformation of data. 
