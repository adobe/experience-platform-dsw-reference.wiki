# Guide to convert Data Access code to Platform SDK in Python


## Basic read


```python
#Old Python
from data_access_sdk_python.reader import DataSetReader
reader = DataSetReader()
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>")
df.head()
```

```python
#New Python

%env ENV_CATALOG_URL=https://platform.adobe.io/data/foundation/catalog
%env ENV_QUERY_SERVICE_URL=https://platform.adobe.io/data/foundation/query

from platform_sdk.dataset_reader import DatasetReader
dataset_reader = DatasetReader(PLATFORM_SDK_CLIENT_CONTEXT, "<dataset id>")
df = dataset_reader.limit(100).read()
df.head()
```

Please note that in the new version, `ims_org` is implicit.  Also the environment variable setting will go away once we embedded into the image.

## Batch ID

Along with the new package, batch id will not be referenced.  Please use `offset` and `limit` to scope the data read

```
df = dataset_reader.limit(100).offset(1).read()
df.head
```
