The following set of snippets illustrates how to write back data on the platform using one of the supported kernels. You may write back data from JupyterLab or custom recipe code.

## Python3
## Python Data Access SDK 0.5.7
```
from data_access_sdk_python.writer import DataSetWriter

writer = DataSetWriter()
writer.write(data_set_id="<dataset id>", dataframe=<dataframe>, ims_org="<ims org>")
```

## R
## Data Access R SDK 0.5.7
```
library(reticulate)
use_python("/usr/local/bin/python3")

writer <- psdk$writer$DataSetWriter()
writer$write(data_set_id="<dataset id>", dataframe=<dataframe>, ims_org="<ims org>")
```

## PySpark3

```
serviceToken = "<service token>"
userToken = "<user token>"

dataFrame.write.format("com.adobe.platform.dataset").option("orgId", "<org id>").option("serviceToken", serviceToken).option("userToken", userToken).option("serviceApiKey", "<service api key>").save("<dataset id>")
```

## Scala

```
serviceToken = "<service token>"
userToken = "<user token>"

dataFrame.write.format("com.adobe.platform.dataset").option("orgId", "<org id>").option("serviceToken", serviceToken).option("userToken", userToken).option("serviceApiKey", "<service api key>").save("<dataset id>")
```