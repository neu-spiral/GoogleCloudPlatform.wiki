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

