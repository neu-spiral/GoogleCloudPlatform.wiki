# Welcome!
This page is intended to walk you through getting started with Google Cloud Platform (GCP) Compute Engine for Research. We will cover the following basic steps:

1. Creating an Account
2. Navigating the Web Interface
3. Creating a Project
4. Starting a Virtual Machine
5. Logging in to a Virtual Machine
6. Moving data to/from a Virtual Machine
7. Stopping a Virtual Machine
8. Deleting a Virtual Machine

Throughout the tutorial, there will be links to pages both within this wiki and in Google's documentation to more in-depth discussions about the many ways of completing all of these tasks. 

### Creating an Account
In order to do _anything_ with GCP, you must first create an account. If you have already done this, great! If not, you can create an account (with some free credits as of 6/5/2018) here: [https://cloud.google.com/](https://cloud.google.com/)

### Navigating the Web Interface
Once you have your account set up, the fastest way to get started is to use the web interface, called the "Google Cloud Console". The main page is [console.cloud.google.com](console.cloud.google.com). For this tutorial, we will learn how to provision and ssh into a virtual machine from the web interface.

### Creating a Project
In order to create a project, click on the projects dropdown to the left of the search bar on the main console page and click "New Project" in the upper right corner. Name the project whatever you want - this tutorial will call it TestProject.

### Creating a Bucket
Buckets are the main place that data is stored on GCP (though there are alternatives, such as the [DataStore](https://cloud.google.com/appengine/docs/standard/java/datastore/) for NoSQL document databases). Creating a bucket is very simple. In the hamburger menu in the top left corner of the console, choose "Cloud Storage" then "Browser" and click "Create Bucket". More on GCP buckets on this [documentation.](https://cloud.google.com/storage/docs/json_api/v1/buckets)

### Starting a VM
Now that you have an account and a project, it is time to provision a machine. First, Compute Engine must be activated for billing. In the hamburger menu in the top left corner of the console, choose "Compute Engine" and "enable billing". If for some reason you have not yet set up a billing account, there is information about this at [this link.](https://cloud.google.com/billing/docs/how-to/manage-billing-account)
Once the Compute Engine is enabled for billing, click on "create instance" to begin provisioning a Virtual Machine. Then, the choices are [documented by Google here](https://cloud.google.com/compute/docs/machine-types).

### Logging in to a VM


### Moving Data to a VM


### Billing Information