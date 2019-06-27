Once we have a Map object already trained, we will use it to classify some data on it. For that we will use:

`my_classification = classification(som, classification_data, other, tagged)`

**Parameters**:

- `som` : **Required** 

  The previously trained Map object

- `classification_data`: **Required**

  A _Numpy array_ of (N*M) where N is the number of data entries and M is the number of characteristics of the data. M must be the same as the number of characteristics of the training data

- `other`: **Optional** - Default = None

  _Dataframe_ with additional data that will appear on the classification_map

- `tagged`: **Optional** - Default = False

  Indicates if the first column of `classification_data` are tags or not