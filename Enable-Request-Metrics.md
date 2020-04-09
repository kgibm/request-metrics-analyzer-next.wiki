How to enable collection of metrics on a WebSphere Application Server

1. Open Admin Console of WebSphere Application Server
1. In the navigation tree, expand "Monitoring and Tuning"
1. Click Request Metrics
1. Enable RM by checking the "Prepare servers for request metrics collection" checkbox
1. Specify the Components RM data should be gathered for ("Components to be instrumented": None, All, Custom)
1. Select "Debug" in the "Trace level" field
1. In the "Request metrics Destination" section, check "Standard Logs" (RM records will be written to the SystemOut.log file)
