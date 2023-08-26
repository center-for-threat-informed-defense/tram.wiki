
## Report Troubleshooting

### How long until my queued report is complete?

A queued report should only take about a minute to complete.

### Why is my report stuck in queued?

This is likely a problem with the processing pipeline. If the pipeline is not
working when you are running TRAM via docker, then this might be a TRAM-level
bug. If you think this is the case, then please file an issue and we can tell
you how to get logs off the system to troubleshoot.

### Do I have to manually accept all of the parsed sentences in the report?

Yes. The workflow of TRAM is that the AI/ML process will propose mappings, but a
human analyst needs to validate/accept the proposed mappings.

## Requirements

* [python3](https://www.python.org/) (3.7+)
* Google Chrome is our only supported/tested browser
