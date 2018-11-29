The following set of snippets illustrates how to access data on the platform using one of the supported kernels. You may access Data from JupyterLab or custom recipe code.

## Python3

```
from data_access_sdk_python.reader import DataSetReader
from datetime import date

reader = DataSetReader()
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>",batch_id="<batch id>")
df.head()
```

## R

```
library(reticulate)
use_python("/usr/local/bin/python3")

psdk <- import("data_access_sdk_python")
reader <- psdk$reader$DataSetReader()
df <- reader$load("<dataset id>", "<ims org id>")
df
```

## PySpark3

```
pd = spark.read.format("com.adobe.platform.dataset").option('orgId', "<ims org id>").load("<dataset id>")
pd.describe()
```

## Scala

```
import com.adobe.platform.dataset.DataSetOptions

var dataFrame = spark.read.format("com.adobe.platform.dataset").option(DataSetOptions.orgId, "<ims org id>").option(DataSetOptions.batchId, "<batch id>").load("<dataset id>")
dataFrame.printSchema()
dataFrame.show()
```
 