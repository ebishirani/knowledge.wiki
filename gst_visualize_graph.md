Gstreamer has a feature that can be used to export a pipe line graph. Exported graph is saved in a file with .dot extension. To obtain .dot file it is needed to set an environment variable named "GST_DEBUG_DUMP_DOT_DIR" to point to the folder where user wants the .dot file to be placed.
This variable can be set globally with export command as fallow:
```
export GST_DEBUG_DUMP_DOT_DIR=/path/to_desierd_location
```
Or it can be defined during the application invocation as fallow:
```
GST_DEBUG_DUMP_DOT_DIR=/path/to_desierd_location gst-launch-1.0 {…}
GST_DEBUG_DUMP_DOT_DIR=/to_desierd_location ./custom_application
```
## Note: 
If the directory does not exist, GStreamer will not create it. user will need to do that on his/her own.

If user using a custom GStreamer application, he/she will need to use GStreamer debug macros to trigger pipeline generation.

[GST_DEBUG_BIN_TO_DOT_FILE()](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/gstreamer-GstInfo.html#GST-DEBUG-BIN-TO-DOT-FILE:CAPS) and [GST_DEBUG_BIN_TO_DOT_FILE()](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/gstreamer-GstInfo.html#GST-DEBUG-BIN-TO-DOT-FILE-WITH-TS:CAPS) are macros that can be used to trigger pipeline generation.

If user uses gst-launch-1.0, a new pipeline graph will be generated on each pipeline state change. If user uses a custom GStreamer app, pipeline files will only be triggered based on his/her invocation of the GST_DEBUG_BIN_TO_DOT_FILE() macros. Perhaps a single pipeline graph will be generated if he/she follow the recommendation above. Multiple graphs will only be generated if he/she invokes the macro multiple times.

To visualize generated graph user can use graphviz app:
```
dot -T{format} input_file > output_file
```
For example to generate a pdf file of graph next command should be use:
```
dot -Tpdf graph.dot > destination_file.pdf
```
Graphviz supports [a variety of output types](https://www.graphviz.org/doc/info/output.html).