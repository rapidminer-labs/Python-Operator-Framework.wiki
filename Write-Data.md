
This part of the framework utilizes two Operators
* ##  1) Create Write Data  Object

 This operators allows you to provide the required Python Script and definition of parameters you would like the end users to have access to. The following files are required. 

 **script:** This script focuses on using Python Code to write data to other systems.

 
 **Parameters File:** This XML file provides parameters that are exposed to the user to control read of data. Parameters that the user can control to influence the transformation are automatically shown to user in the RapidMiner parameter Panel for "Write Data using Python Object" Operator.

The output of this operator is an IOObject that can be saved and shared via RapidMiner repository. It can be then used by any RapidMiner user with this extension framework to write data sets
 ### Details of  Script : This python file must have one rm_main function with following signature. The first variable provides the values of variables and the operator can take multiple datasets and return multiple datasets
~~~
def rm_main(data,params) 
	params_dict = process_params(params)
	#your python data transformation code goes here
	#	
	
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




* ##  2) Write Data using Python Object


This Operator allows the user to take a Python Write Data IOObject and output the data using the script logic. This operator takes the IOObject created by "Create Write Data Object" and  data set.

The parameter panel of this operator shows parameters made available to control the write  of data. 
