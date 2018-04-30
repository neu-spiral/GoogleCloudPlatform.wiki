## Google Cloud Storage (Buckets)

# Creating a Bucket 
A bucket can be simply created or deleted via the web GUI on the Storage tab. However, here we discuss how to interact with the cloud storage using Python code, which is more nuanced and also desired. We use the client library Google Cloud Storage API. 

* The first step is installing the library: 
```
pip install --upgrade google-cloud-storage
```
* The second step is providing authentication. Simply follow the instructions in the Setting up authentication [here](https://cloud.google.com/storage/docs/reference/libraries#client-libraries-install-python). A JSON file will be downloaded. Set the environment variable to confirm your credentials:
```
export GOOGLE_APPLICATION_CREDENTIALS="[PATH]"
```
Set the PATH to the address of the JSON file. 
* Then we can create a bucket by this simple Python code:
```python 
# Imports the Google Cloud client library
from google.cloud import storage

# Instantiates a client
storage_client = storage.Client()

# The name for the new bucket
bucket_name = 'my-new-bucket'

# Creates the new bucket
bucket = storage_client.create_bucket(bucket_name)

print('Bucket {} created.'.format(bucket.name))
```
Note that the bucket name needs to be available. 