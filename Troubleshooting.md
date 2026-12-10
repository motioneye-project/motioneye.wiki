
* [Raspberry PI Camera Module Not Detected](#raspberrypi-camera-module-not-detected)
* [Legacy MMAL camera stack](#Legacy-MMAL-camera-stack)
* [Libcamera camera stack](#Libcamera-camera-stack)
* [Raspberry Pi NoIR cameras](#Raspberry-Pi-NoIR-cameras)
* [Camera Frame Keeps Showing No Camera Symbol](#camera-frame-keeps-showing-no-camera-symbol)
* [HTTPS Camera Is Refused](#https-camera-is-refused-certificate-verify-failed)
* [Getting The Log File](#getting-the-log-file)


***

### Raspberry PI Camera Module Not Detected

Make sure that:

* you have connected the camera to the right port, the Raspberry PI has two identical ports for the camera module and for the display module
* the ribbon cable is fully inserted, correctly oriented, and not damaged
* you are using a genuine Raspberry Pi camera module supported by your camera stack

### Legacy MMAL camera stack

Applies to:

* Raspberry Pi OS Buster and earlier
* Raspberry Pi OS Bullseye with the Legacy Camera option enabled (`raspi-config` → Interface Options → Legacy Camera)
* Only supported by Motion version 4.6 and earlier
* Not compatible with the Raspberry Pi Camera Module 3

Make sure that:

* the `bcm2835-v4l2` kernel module is loaded (for example by adding it to `/etc/modules`) and reboot afterwards
* you have enabled the camera using `raspi-config` 
* you have allocated at least 128 MB of RAM to the GPU
* the command `raspistill -o cam.jpg` captures an image from the camera, without complaining

### Libcamera camera stack

Applies to:

* Raspberry Pi OS [Bullseye and later](https://www.raspberrypi.com/news/bullseye-camera-system/)
* 64-bit operating systems only (an upstream issue currently prevents this approach from working on 32-bit systems)
* Motion 4.7.1
* After following the official installation [instructions](https://github.com/motioneye-project/motioneye#installation) 

The libcamera camera stack is not yet natively supported by Motion 4.7. The [recommended approach](https://motion-project.github.io/motion_config.html#basic_setup_picam) is to use libcamerify, which provides a V4L2 compatibility layer, allowing the camera to be added to motionEye as a V4L2 device.

Before configuring motionEye, verify that the camera is detected and that both commands complete without complaining:
```
rpicam-hello --list-cameras
rpicam-hello
```

#### motionEye 0.45.0 and later

motionEye loads libcamera's V4L2 compatibility layer itself, for Motion and for the camera detection, when its path is set as `libcamera_v4l2` in `/etc/motioneye/motioneye.conf`. `motioneye_init` does both, installing the `libcamera-v4l2` package and setting the path; on a Raspberry Pi it asks for it, or it can be given on the command line:

```
sudo /opt/motioneye/bin/motioneye_init --libcamera
```

To set it up by hand instead, install the package, look up the path of `v4l2-compat.so`, and add it to `/etc/motioneye/motioneye.conf`:

```
sudo apt install libcamera-v4l2
dpkg -L libcamera-v4l2 | grep '/v4l2-compat\.so$'
```

```
libcamera_v4l2 /usr/libexec/aarch64-linux-gnu/libcamera/v4l2-compat.so
```

Then restart motionEye with `sudo systemctl restart motioneye`. Starting the service through `libcamerify`, as below, is not needed any more.

Other V4L2 cameras on the same system, like USB webcams, are then seen through the layer too: they have no controls (brightness etc.) and are listed by their libcamera name. While Motion uses a camera, its resolutions cannot be read through the layer, so a common list of resolutions is offered. Motion 4.7.0 or newer is recommended: older versions leave zombie processes behind, and before 4.6.0 they fail on arm64.

#### motionEye 0.44.0 and earlier

Install the required packages:

```
sudo apt install libcamera-v4l2 libcamera-tools

```

Configure the motionEye service to start through `libcamerify`:

```
sudo sed -i '/libcamerify/! s|^ExecStart=|&/usr/bin/libcamerify |' /etc/systemd/system/motioneye.service
sudo systemctl daemon-reload
sudo systemctl restart motioneye
```

#### Choosing the camera device

After adding the camera in motionEye, make sure the listed "Camera Device" in the "Video Device" section of the GUI matches the device node (`/dev/video*`) reported by `v4l2-ctl --list-devices` for your camera. With only a single camera attached, this will usually be `/dev/video0`.

### Raspberry PI NoIR cameras

When using a Raspberry Pi NoIR camera with the `libcamera` camera stack, the image may appear blue or green due to incorrect colour balance. This is because the default `libcamera` tuning file is intended for standard camera modules. NoIR cameras require a dedicated `*_noir.json` tuning file, which can be selected manually by setting an environment variable in the motionEye systemd service.

First, determine your camera model:

```bash
rpicam-hello --list-cameras
```

Then list the available tuning files. The location depends on your Raspberry Pi model:

```bash
# Raspberry Pi 4 and earlier
ls /usr/share/libcamera/ipa/rpi/vc4/

# Raspberry Pi 5 and later
ls /usr/share/libcamera/ipa/rpi/pisp/
```

Edit the motionEye systemd service:

```bash
sudo nano /etc/systemd/system/motioneye.service
```

Under the `[Service]` section, add the following environment variable, replacing `/vc4/ov5647_noir.json` with the correct path and NoIR tuning file for your camera:

```ini
Environment=LIBCAMERA_RPI_TUNING_FILE=/usr/share/libcamera/ipa/rpi/vc4/ov5647_noir.json
```

Finally, reload the systemd configuration and restart motionEye:

```bash
sudo systemctl daemon-reload
sudo systemctl restart motioneye
```

### Camera Frame Keeps Showing No Camera Symbol

Make sure you have set the "Frame Rate Dimmer" preference to a value greater than 0.

### HTTPS Camera Is Refused: "certificate verify failed"

When a network camera or a simple MJPEG camera with an `https://` URL is added, motionEye tests the URL and checks the camera's certificate. A self-signed certificate fails that check. From 0.45.0 on the Add Camera dialog then shows `certificate verify failed: self-signed certificate`; on 0.44.0 it keeps waiting and ends with a generic error.

#### motionEye 0.45.0 and later

Turn off *Verify certificate* in the Add Camera dialog. The switch shows once the URL starts with `https://`. It applies to the test in that dialog only and is not saved: afterwards motion fetches the stream, and motion does not check certificates.

The old `validate_certs` option is gone. A leftover line in `motioneye.conf` only gives a warning at start.

To keep the check on instead, add the camera's certificate to the trusted certificates of the system motionEye runs on (in Docker that is the container), and add the camera by the name or IP address the certificate is issued for. On Debian: save the certificate as a `.crt` file in `/usr/local/share/ca-certificates/`, run `update-ca-certificates` and restart motionEye.

A simple MJPEG camera is loaded by your browser, not by motionEye. The browser has to trust the certificate too, or the picture stays empty.

#### motionEye 0.44.0 and earlier

Set `validate_certs false` in `motioneye.conf` and restart motionEye. Also type the port in the URL (`https://camera:443/...`): without one, the test asks port 80.

For a remote motionEye camera, see [[Remote motionEye Cameras]].

### Getting The Log File

Assuming you're using systemd to run motionEye, the following command will generate the `motioneye.log` file that you can attach to an issue or simply, to see what's going on under the hood:

    journalctl -u motioneye > motioneye.log