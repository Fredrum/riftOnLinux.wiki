Welcome to the riftOnLinux wiki!

To make Ubuntu desktop visible:  
(does not seem to work in tty)  
https://wiki.archlinux.org/title/Kernel_mode_setting  

riftDriverPi  
(add user to sudoers file?)  
sudo su root  
sudo cat modified_rift_edid_01.bin > /sys/kernel/debug/dri/1/HDMI-A-2/edid_override  
(?? unplug+re-plug Rift hdmi  )
