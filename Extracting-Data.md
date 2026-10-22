Data extraction in CiThruS2 requires external dependencies. If you are using a packaged build, all the dependencies are always included, but if you are building from source, they are optional and must be obtained by running the setup script (see [Getting Started](https://github.com/ultravideo/CiThruS2/wiki/Getting-Started)).

If the existing data extraction features are not what you need, you can also implement other methods yourself by using the pipeline module. This will require some programming. See the [Pipeline Module page](https://github.com/ultravideo/CiThruS2/wiki/Pipeline-Module) for more information.

# Video capture
CiThruS2 can capture video data from a virtual camera in the environment and either stream it as an HEVC encoded RTP stream, publish the raw images using ROS 2-compatible DDS, or save the frames as individual PNG images. Both color and depth data can be captured.

To access the video streaming menu, open the main menu by pressing ESC on the keyboard and then select "Video Capture." From there, you can adjust the settings to your liking and press "Start Capture" to start video capture. You can select whether to stream or save the video data using the Mode switch.

## RTP streaming mode
RTP streaming is enabled by setting the Mode switch in the video capture menu to "RTP Stream". It requires the optional dependencies Kvazaar (or NVENC) and uvgRTP.

The video will be encoded with HEVC and transmitted as RTP packets. You can select the IP address and port where the stream will be sent, and also some encoding parameters to control the video quality, bitrate and processing speed. The cross-platform software encoder Kvazaar will be used by default, but on Windows computers with NVIDIA GPUs, it's also possible to use NVENC for hardware-accelerated encoding.

Depth data can be included with the color data by using the View Synthesis menu instead of the Video Capture menu. The view synthesis data also includes timestamps, the positions, rotations and fields of view of the cameras, and the range of the depth data. This additional data is embedded into SEI messages of type User Data Unregistered alongside the video stream. The view synthesis functionality is currently tied to a specific occlusion removal use case, so it is unfortunately not the most convenient for general data capture.

## DDS (ROS 2) publishing
DDS publishing is enabled by setting the Mode switch in the video capture menu to "DDS (ROS 2)". It requires the optional dependency Fast DDS. It does NOT require installing any version of ROS 2.

In this mode, the video data will be sent as raw images under the DDS topic `rt/CiThruS2/camera/image_raw`. Camera parameters will also be sent under `rt/CiThruS2/camera/camera_info`. These topics use the ROS 2 standard message types `sensor_msgs/msg/Image` and `sensor_msgs/msg/CameraInfo`, respectively. ROS 2 can receive the data from these topics as if it was sent through ROS.

## Saving to files
Saving to files is enabled by setting the mode switch in the video capture menu to "Save to File". It requires the optional dependency fpng.

The video is saved as individual frames into PNG files in the desired output directory. This can be used to record lossless output.

### Image segmentation
In the file saving mode, it's possible to include automatically generated image segmentation data with the captured images. This is activated by setting the image segmentation mode in the mode-specific options to either Semantic or Instance. Currently, CiThruS2 can segment cars, humans and bicycles into separate objects and output a pixel mask, bounding box, class and unique ID for each of them. CiThruS2 also attempts to calculate a simplified polygon from the pixel mask, but currently the polygon fails to fully cover the object if it is split into multiple parts due to something else being in the way. The pixel masks will be included in the captured image files alongside the normal images, and the other segmentation data will be saved per-frame into segmentation.json in the same directory where the image files are.

In semantic segmentation mode, objects are only assigned class IDs but not unique IDs, meaning that two overlapping objects of the same class will not be easily separable. In instance segmentation mode, each individual object can be separated based on its unique ID. The unique ID of an object will never change, so it is consistent between frames. CiThruS2 can only assign 255 unique object IDs per image due to Unreal Engine rendering limitations, but there can be more than 255 total segmented objects in the environment, as CiThruS2 will attempt to reserve the limited IDs for only those objects that are currently visible. If the 255 object limit is crossed, the remaining objects will not be assigned a unique ID, but they will still have a class ID.

The automatic segmentation is quite slow, so if you want to capture data at a higher frame rate, you can lock the simulation frame rate in the Traffic Simulation tab of the main menu. This will advance the simulation at a constant time interval each frame, ensuring the captured data can be played back at the desired frame rate regardless of how much real time it actually took to simulate it.

# Publishing traffic data
Data of the ego vehicle and its surrounding traffic can be published or recorded in real time. This includes the positions, rotations, velocities and types of the traffic participants.

To access the publishing menu, open the main menu by pressing ESC on the keyboard and then select "PubSub." From there, you can adjust the settings to your liking and press "Start Publishing" to start publishing. Using the Mode switch, you can select whether to publish the data using MQTT or DDS, or save it to files.

## MQTT publishing
MQTT publishing is enabled by setting the Mode switch in the PubSub menu to "MQTT". It requires the optional dependency Eclipse Paho MQTT C++ Client Library.

To publish data via MQTT, you need to connect to an external MQTT broker. This is done by giving the broker URI, username and password to CiThruS2 in the mode-specific publishing options. TLS/SSL is supported. Nothing will be published if the broker connection fails. The data is published as JSON strings under the MQTT topics `/CiThruS2/Vehicle` and `/CiThruS2/Traffic`.

## DDS (ROS 2) publishing
DDS publishing is enabled by setting the Mode switch in the PubSub menu to "DDS (ROS 2)". It requires the optional dependency Fast DDS. It does NOT require installing any version of ROS 2.

Currently, only the ego vehicle data is published, as it can be done easily with the standard message types included with ROS 2, while publishing other data would require custom message types. The data is published under the DDS topics `rt/CiThruS2/Vehicle/imu`, `rt/CiThruS2/Vehicle/acceleration` and `rt/CiThruS2/Vehicle/magnetometer`, which use the standard ROS 2 message types `sensor_msgs/msg/Imu`, `geometry_msgs/msg/AccelStamped` and `sensor_msgs/msg/MagneticField`, respectively. ROS 2 can receive the data from these topics as if it was sent through ROS.

## Saving to files
Saving to files is enabled by setting the mode switch in the PubSub menu to "Save to File". It does not require any optional dependencies.

The traffic data is saved as JSON files in a directory structure that follows the topic names.