# Google Cloud Storage 
Here, we cover these topics.
* [Buckets](#buckets)
* [Mounting](#https://github.com/neu-spiral/Google_Cloud_Platform/wiki/mounting-cloud-storage-buckets )
* [Code Repositories](#code-repositories)
* [Additional Links](#additional-links)
# Buckets
## Creating a Bucket 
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
# Uploading an Object
Use the follwing Python function to upload obejcts to a desired bucket:
```python
def upload_blob(bucket_name, source_file_name, destination_blob_name):
    """Uploads a file to the bucket."""
    storage_client = storage.Client()
    bucket = storage_client.get_bucket(bucket_name)
    blob = bucket.blob(destination_blob_name)

    blob.upload_from_filename(source_file_name)

    print('File {} uploaded to {}.'.format(
        source_file_name,
        destination_blob_name))
```
# Downloading an Object
Use the follwing Python function to download obejcts from a desired bucket:
```python 
def download_blob(bucket_name, source_blob_name, destination_file_name):
    """Downloads a blob from the bucket."""
    storage_client = storage.Client()
    bucket = storage_client.get_bucket(bucket_name)
    blob = bucket.blob(source_blob_name)

    blob.download_to_filename(destination_file_name)

    print('Blob {} downloaded to {}.'.format(
        source_blob_name,
        destination_file_name))
```
# Deleting an Object
To deleta a blob use this function:
```python
def delete_blob(bucket_name, blob_name):
    """Deletes a blob from the bucket."""
    storage_client = storage.Client()
    bucket = storage_client.get_bucket(bucket_name)
    blob = bucket.blob(blob_name)

    blob.delete()

    print('Blob {} deleted.'.format(blob_name))
```
# Others
Besides the commonly used functions, listed above, for a complete list of functions see [here](https://cloud.google.com/storage/docs/how-to). Also, you can fund the corresponding codes for other languages or shell commands.  