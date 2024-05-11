


daemon on
setup_mode off
; pid_file value
; log_file value
log_level 6
; target_dir value
target_dir /opt/IB/MOTION
videodevice /dev/video0
ideo device.  See motion_guide.html
; vid_control_params value
work camera stream.
; netcam_url value
g. vc.ril.camera for pi camera).
; mmalcam_name value
rs (see raspivid/raspistill tool documentation)
; mmalcam_control_params value
width 1920
height 1080
framerate 24
text_left CAMERA1
text_right %Y-%m-%d\n%T-%q
emulate_motion off
threshold 5000
; noise_level 32
despeckle_filter EedDl
minimum_motion_frames 1
event_gap 60
pre_capture 3
post_capture 5
; on_event_start value
; on_event_end value
; on_movie_end value
picture_output off
picture_filename %Y%m%d%H%M%S-%q
movie_output on
movie_max_time 60
movie_quality 100
movie_codec mpeg4
movie_filename %t-%v-%Y%m%d%H%M%S
webcontrol_port 8080
webcontrol_localhost off
webcontrol_parms 0
stream_port 8081
stream_localhost off
stream_quality 40
stream_maxrate 20
; camera /usr/etc/motion/camera1.conf
; camera /usr/etc/motion/camera2.conf
; camera /usr/etc/motion/camera3.conf
; camera /usr/etc/motion/camera4.conf
; camera_dir /usr/etc/motion/conf.d
movie_passthrough on
