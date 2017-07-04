# Software calibration

Calibration must be done for each camera and for each stereo pair. Calibration consists of capture phase, where calibration images are recorded, and calibration phase, where camera parameters are estimated from the calibration images. For stereo calibration the distance and rotation between cameras is estimated.

## Commands

### Capture rtv1 images

```
python capture.py capture_rtv1 --video_url 'http://rtv1.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview='
python capture.py capture_rtv1b --video_url 'http://rtv1b.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview='
python capture_stereo.py capture_stereo_rtv1 --left_video_url 'http://rtv1b.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview=' --right_video_url 'http://rtv1.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&
```

### Calibrate rtv1
```
python calibrate.py capture_rtv1 calibration_rtv1.npz
python calibrate.py capture_rtv1b calibration_rtv1b.npz
python calibrate_stereo.py capture_stereo_rtv1 calibration_rtv1.npz calibration_rtv1b.npz calibration_stereo_rtv1.npz
```

### Capture rtv2 images

```
python capture.py capture_rtv2 --video_url 'http://rtv2.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview='
python capture.py capture_rtv2b --video_url 'http://rtv2b.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview='
python capture_stereo.py capture_stereo_rtv2 --left_video_url 'http://rtv2b.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview=' --right_video_url 'http://rtv2.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&
```

### Calibrate rtv2
```
python calibrate.py capture_rtv2 calibration_rtv2.npz
python calibrate.py capture_rtv2b calibration_rtv2b.npz
python calibrate_stereo.py capture_stereo_rtv2 calibration_rtv2.npz calibration_rtv2b.npz calibration_stereo_rtv2.npz
```

### Capture rtv3 images

```
python capture.py capture_rtv3 --video_url 'http://rtv3.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview='
python capture.py capture_rtv3b --video_url 'http://rtv3b.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview='
python capture_stereo.py capture_stereo_rtv3 --left_video_url 'http://rtv3b.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&nopreview=' --right_video_url 'http://rtv3.local:5000/?width=640&height=480&framerate=40&drc=high&hflip=&
```

### Calibrate rtv3
```
python calibrate.py capture_rtv3 calibration_rtv3.npz
python calibrate.py capture_rtv3b calibration_rtv3b.npz
python calibrate_stereo.py capture_stereo_rtv3 calibration_rtv3.npz calibration_rtv3b.npz calibration_stereo_rtv3.npz
```

## Hints

### Capture

 * Images are captured only when chess pattern is recognized (you can see it on screen). In terminal window you can also see how many images are acquired. Default is to collect 100 images.
 * Try to cover entire viewable area. After every capture there is 1s delay, which gives plenty of time to move around.
 * Try to cover different distances from screen, for example do one round at 2m and another round at 1m distance.
 * Try to produce different angles for the calibration pattern.

### Camera calibration

Calibration prints out RMS and camera_matrix. RMS should be below 0.2. Camera matrix contains focal lengths in pixels, theoretical estimates are 528, practical calibration results around 500 seemed to work fine. If you get something completely off, like 90 or 1000, then something is wrong.

### Stereo calibration

For stereo check the stereo_trans_matrix, which contains distance between two cameras along all three axes. It should be something like [-100 0 0], meaning that 100mm between cameras along x axis and zeros along y,z axes. "distance between cameras on a common plane" shows basically the same thing and should be also around 100.
