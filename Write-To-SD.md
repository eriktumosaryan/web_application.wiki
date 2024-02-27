# How to Write image to SD 

## 1. Connect you SD to computer 
To do that you need SD card and adapter. 

## 2. Download Image 

For example we will try to download **Raspberry Pi Desktop for PC and Mac** os from [Link](https://www.raspberrypi.com/software/raspberry-pi-desktop).

## 3. Erase SD card 
Open Disk Utility: And Follow to this link instructions  [Link](https://shotkit.com/format-sd-card-mac/).

## 4. Steps to write Raspbian OS image file to SD cards:

Find your SD card name such as **/dev/disk2** To do that you can type this command in terminal `diskutil list`

<a href="https://drive.google.com/uc?export=view&id=<FILEID>"><img src="https://drive.google.com/uc?export=view&id=1HvAkrEwADuuYjfOyVcftNUBGJgD7PZfJ" style="width: 300px; max-width: 100%; height: 300px" title="Click to enlarge picture" />

## 5. Write to SD
`sudo dd bs=1m if=`Location/of/your/img/file` of=/dev/disk4`

To fix port problem or permission problem please use [Link](https://discussions.apple.com/thread/7749332?sortBy=best)

[Link](https://osxdaily.com/2018/10/09/fix-operation-not-permitted-terminal-error-macos/)
    