### A) NOOBS does not produce an output on your display device 

Try the following;

1. Create an SD card containing NOOBS as per the instructions on the [README](https://github.com/raspberrypi/noobs/blob/master/README.md)

2. Before booting the Pi with the SD card, copy a known-good `config.txt` to the card

3. Add `hdmi_safe=0` to `config.txt`

4. Boot the Pi

For further details on possible HDMI settings see http://elinux.org/RPiconfig