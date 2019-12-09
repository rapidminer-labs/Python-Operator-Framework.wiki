## Separate features and labels  

~~~    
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


### Process parameters

~~~
def process_params(params):

	params_dict = dict(zip(params.key,params.value))
	#replace string None with KeyWord None
	for key,value in params_dict.items():
		if value == 'None':
			params_dict[key] = None
	return params_dict
~~~