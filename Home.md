# Google Cloud Platform 
Welcome to the Google Cloud Platform for Research wiki!

This is a guide for creating virtual machines (VM) and running jobs on Google Cloud Platform. 
* [Overview](https://github.com/neu-spiral/Google_Cloud_Platform-/wiki#overview)
* [Main Topics](#main-topics )

Some things to note about this wiki...
* Running instances on GCP costs money. <b>Be aware of what you are doing and whether you want to pay for it.</b>
* Our initial coverage is limited to the Compute Engine and DataProc, specifically how to use them to run computationally intensive experiments. GCP has many other features. We do not discuss them.
* We are academics using GCP for research. We probably do not use best practices relative to industry standards all (most) of the time, nor are we necessarily aware of them. If this does not describe your use case, perhaps this wiki is not for you.
* Google does not prioritize maintenance of the web Console interface. Things may change or break with little notice.

## Overview 
Google Cloud Platform ([GCP](https://cloud.google.com/)), offered by Google, is a suite of cloud computing services that runs on the same infrastructure that Google uses internally for its end-user products, such as Google Search and YouTube. Some services that are of interest to researchers are Compute Engine, which provides on-demand virtual machines with different compute capabilities, and DataProc, which provides machines optimized for usage of Apache Spark and other distributed services. GCP also provides cloud storage, source code hosting, monitoring features, and ready-made ML solutions. A handy cheat sheet of all GCP products can be found [here](https://github.com/gregsramblings/google-cloud-4-words) (credits to GitHub user [gregsramblings]( https://github.com/gregsramblings)).

## Main Topics 
* [Getting Started](getting-started)
* [Compute Engine](compute-engine)
* [Storage](Google-Cloud-Storage#google-cloud-storage)
* [Dataproc](Dataproc#dataproc)
* [Troubleshooting / FAQ](Troubleshooting-and-FAQ)