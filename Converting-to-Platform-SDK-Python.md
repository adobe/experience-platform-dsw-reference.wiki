# Guide to convert Data Access code to Platform SDK in Python

```python
#Old Python
from data_access_sdk_python.reader import DataSetReader
reader = DataSetReader()
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>")
df.head()
```

```python
#New Python
from platform_sdk.dataset_reader import DatasetReader
dataset_reader = DatasetReader(PLATFORM_SDK_CLIENT_CONTEXT, "<dataset id>")
df = dataset_reader.limit(100).read()
df.head()
```