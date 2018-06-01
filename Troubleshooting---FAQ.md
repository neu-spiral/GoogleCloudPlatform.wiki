This is a page with tips and tricks, common problems and suggested solutions, frequently asked questions, and otherwise unclassified topics.


1. The GCP web interface is no longer being maintained.  It provides just the basics. However, when using the web interface, look for the "Equivalent REST or command line" link at the bottom of the page to learn how to do things using HTTP requests or the `gcloud` command. For example, you can find the following link at the bottom of the "Create an instance" page in Compute Engine:
![Equivalent REST for creating a VM instance](https://pbs.twimg.com/media/DenTR2PUEAA1UZM.jpg:large)

2. By default, you can't monitor RAM usage in a VM instance. However, you can install [Stackdriver Monitoring Agent](https://cloud.google.com/monitoring/agent/) on the VMs in order to track it. It will report memory usage in Bytes and Percentage, [here](https://cloud.google.com/monitoring/api/metrics_agent#agent-memory) is more information.

3. Different zones (in the Compute Engine) have different hardware available to them.
