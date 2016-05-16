## Current Tools

To help with development, there are also several tools:

* **cmd** - sends simple motor commands (**needs updating**)
* **image_view** - displays on the localhost, images send by the vision server. Note, these are base64 encoded and optionally compressed, so you need this just to see them.
* **mjpeg-server** - since running `image_view` can be a pain, this grabs images and sends them via standard motion jpeg stream. It is a nice debugging tool.
* **webserver** - a python web server that displays various diagnostic info and other things
* **calibration** - given images of calibration targets, this calibrates a camera (**needs updating**)

## Future Additions

* **message_view** - display topics and services that are currently running
* **error_log** - display a running log of time stamped errors
* **??** - have the web server display topics and services
