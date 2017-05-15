Now that we can stream from Weather Underground _and_ stream from our Lucky shield, wouldn't it be nice if both just happened automatically any time we powered on the Tian?

Lucky for us, starting .ino sketches on boot is Arduino's specialty, but what about the python script? Arduino also made this ridiculously easy thanks to the web IDE. Just navigate to your Tian's IP address or arduino.local again and find the Luci option in the menu. This will bring up another window with lots of tabs. Go to System -> Startup and scroll down to the bottom of the page.

You'll see a box of code. Put the following right above the last line: ```python nohup /root/wunderground-sensehat/wunderground.py &```.

> Note: Change the path if yours is different. Exclude "nohup" if you didn't install it earlier

Save your changes and reboot the Tian. You should see data going into your bucket in a few minutes!

[<< Part 4: Streaming from the Shield](Part-4.-Streaming-from-the-Shield)