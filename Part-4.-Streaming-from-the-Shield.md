Time to stream data from our shield!

The next library we need to install is [Ciao](http://www.arduino.org/learning/tutorials/advanced-guides/ciao). The Ciao library allows us to stream easily from an Arduino sketch.

Follow the exact same steps you did for the Lucky library, only search for "ciao" instead.

<img width="100%" alt="screen shot 2017-05-11 at 4 24 12 pm" src="https://cloud.githubusercontent.com/assets/10930201/25972609/4bdcd964-3666-11e7-939b-464141ceb92f.png">

Now we actually have to go back into the Arduino IDE to activate Ciao on the Linino side. Open up the terminal and enter these commands:

```
opkg update
rm /etc/udev/udev.conf
opkg upgrade arduinoos udev python-base python-light
opkg install ciao
reboot
```

Once your Tian is booted back up, get ready to run the [LuckyStream.ino](https://github.com/initialstate/arduino-tian-weather-hub/blob/master/LuckyStream.ino) sketch. _But first_ **add your Initial State access key to line 11**.

Upload the sketch and you should see new tiles appear inside of your Wunderground bucket (this is because the bucket key, "tianweatherhub", is the same).


![arduino tian dashboard](https://cloud.githubusercontent.com/assets/10930201/26061228/e9b09174-394c-11e7-94db-38c666328726.png)

[<< Part 4: Reading data from the Shield](Part-4.-Reading-data-from-the-Shield) - [Part 5: Running on Boot >>](Part-5.-Running-on-Boot)