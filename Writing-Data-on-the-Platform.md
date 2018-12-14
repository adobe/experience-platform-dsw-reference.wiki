The following set of snippets illustrates how to write back data on the platform using one of the supported kernels. You may write back data from JupyterLab or custom recipe code.

## Python3

```
from data_access_sdk_python.writer import DataSetWriter

catalog_url = "<catalog url>"
ingestion_url = "<ingestion url>"

writer = DataSetWriter(catalog_url, ingestion_url)
writer.write(data_set_id="<dataset id>", dataframe=<dataframe>, ims_org="<ims org>")
```

## R

```
library(reticulate)
use_python("/usr/local/bin/python3")

catalog_url <- "<catalog url>"
ingestion_url <- "<ingestion url>"

writer <- psdk$writer$DataSetWriter(catalog_url, ingestion_url)
writer$write(data_set_id="<dataset id>", dataframe=<dataframe>, ims_org="<ims org>")
```