The following set of snippets illustrates how to write back data on the platform using one of the supported kernels. You may write back data from JupyterLab or custom recipe code.

## Python3
```
# Python Data Access SDK 0.5.7
from data_access_sdk_python.writer import DataSetWriter

writer = DataSetWriter()
writer.write(data_set_id="<dataset id>", dataframe=<dataframe>, ims_org="<ims org>", file_format="json")
```

## R
```
# R Data Access SDK 0.5.7
library(reticulate)
use_python("/usr/local/bin/python3")

writer <- psdk$writer$DataSetWriter()
writer$write(data_set_id="<dataset id>", dataframe=<dataframe>, ims_org="<ims org>", file_format="json")
```

## PySpark3
#### From Recipe Code
```
# Data Access SDK 1.1.12
serviceToken = "<service token>"
userToken = "<user token>"

df.write.format("com.adobe.platform.dataset") 
        .option('orgId', org_id) 
        .option('serviceToken', service_token) 
        .option('userToken', user_token) 
        .option('serviceApiKey', api_key) 
        .save(scored_dataset_id)
```
#### From a Jupyter Lab Notebook

Data Access SDK 1.1.12
1) Run the following cell and obtain the corresponding values for:
* IMS_ORG_ID
* PYDASDK_IMS_SERVICE_TOKEN
* PYDASDK_IMS_USER_TOKEN
```
%%bash
set
```
2) Set the obtained values as string variables in the following cell:
```
IMS_ORG_ID = "<IMS_ORG_ID>"
PYDASDK_IMS_SERVICE_TOKEN = "<PYDASDK_IMS_SERVICE_TOKEN>"
PYDASDK_IMS_USER_TOKEN = "<PYDASDK_IMS_USER_TOKEN>"
```
3) Next, define a schema for the dataframe of interest in the Schemas tab (left nav) -> Create Schema
4) Then, create a dataset using using the defined schema from (3) but without uploading any files.
Note the dataset id and set it as a string variable in the following cell:
```
dataset_id = "<dataset_id>"
```
5) Finally, run the following cell to write the data back to the platform.
```
dataframe_to_write.write.format("com.adobe.platform.dataset")
     .option("orgId", IMS_ORG_ID)
     .option("serviceToken", PYDASDK_IMS_SERVICE_TOKEN)
     .option("userToken", PYDASDK_IMS_USER_TOKEN)
     .option("serviceApiKey", "acp_machineLearning_customer")
     .save(dataset_id)
```

## Scala

```
# Data Access SDK 1.1.12
serviceToken = "<service token>"
userToken = "<user token>"

df.write.format("com.adobe.platform.dataset") 
      .option(DataSetOptions.orgId, orgId) 
      .option(DataSetOptions.serviceToken, serviceToken) 
      .option(DataSetOptions.userToken, userToken) 
      .option(DataSetOptions.serviceApiKey, apiKey) 
      .save(scoredDataSetId)
```