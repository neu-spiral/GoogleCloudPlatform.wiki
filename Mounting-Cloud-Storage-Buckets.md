# Cloud Storage FUSE
Cloud Storage FUSE is an open source FUSE adapter that allows you to mount Cloud Storage buckets as file systems on Linux or OS X systems. 

First, you need to install Cloud Storage FUSE. The installation differs based on your Linux distribution. Find your distribution by typing `cat /etc/*-release`.
Here, I describe the installation for Debian distribution (see [here](https://github.com/GoogleCloudPlatform/gcsfuse/blob/master/docs/installing.md) for other distributions). 

1. Add the gcsfuse distribution URL as a package source and import its public key:
```
export GCSFUSE_REPO=gcsfuse-`lsb_release -c -s`
echo "deb http://packages.cloud.google.com/apt $GCSFUSE_REPO main" | sudo tee /etc/apt/sources.list.d/gcsfuse.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```
2. Update the list of packages available and install gcsfuse.
```
sudo apt-get update
sudo apt-get install gcsfuse

```
After installing gcsfuse, set up credentials for Cloud Storage FUSE, by typing `gcloud auth application-default login`. Next, make a directory on your instance, that you wish to use as a mount to the bucket. Create the desired bucket, if it does not exist, already. Finally, use Cloud Storage FUSE to mount the bucket:
```
 gcsfuse <bucket name> /path/to/mount

```
