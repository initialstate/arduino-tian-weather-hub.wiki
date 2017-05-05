[![IMAGE ALT TEXT HERE](https://github.com/InitialState/wunderground-sensehat/wiki/img/Install%20the%20ISStreamer.png)](https://youtu.be/7tCEkx1xaP8)

We want to stream all of our weather data to a cloud service and have that service turn our data into a nice dashboard that we can access from our laptop or mobile device. Our data needs a destination. We will use Initial State as that destination.

### Step 1: Register for Initial State Account
Go to [https://app.initialstate.com/#/register/](https://app.initialstate.com/#/register/) and create a new account.

### Step 2: Install the ISStreamer
Install the Initial State Python module onto your Tian. In order to install the module, we need to first install the package manager [pip](https://pypi.python.org/pypi/pip).

At the terminal inside of the Arduino web IDE, run the following commands:

```
opkg install python-openssl
opkg install distribute
easy_install pip
pip install ISStreamer
```

> **Note**: If you run into problems installing distribute, you may need to change your opkg package list endpoint. See this thread for how to do that: [https://github.com/aws/aws-iot-device-sdk-arduino-yun/issues/26](https://github.com/aws/aws-iot-device-sdk-arduino-yun/issues/26)

### Step 3: Access Keys
Association with your Initial State account happens because of the Access Key parameter. If you go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find your access key at the bottom of the page under “Streaming Access Keys”. It's the long series of letters and numbers.

![Access Keys](https://github.com/InitialState/beerfridge/wiki/img/access-keys.png)

Every time you create a data stream, that access key will direct that data stream to your account (so don’t share your key with anyone).

### Step 4: Run the Example
Create a Python script (with either vi, nano, or CodeMirror) named **stream.py** that contains the following:

```
import time                                                                    
from ISStreamer.Streamer import Streamer                                       
                                                                               
streamer = Streamer(bucket_name="Stream Example Tian", bucket_key="arduinotian", access_key="Your_Access_Key")
                                                                               
streamer.log("My Messages", "Stream Starting")                                 
while True:                                                                    
    streamer.log("My Messages","on")                                           
    time.sleep(5)                                                              
    streamer.log("My Messages","off")                                          
    time.sleep(5)
```
**_Be sure to add your Initial State access key to the 4th line_**

Save and run the test script to make sure we can create a data stream to your Initial State account. Run the following:

```
$ python stream.py
```

### Step 5: Profit
Go back to your Initial State account in your web browser. A new data bucket called “Stream Example Tian” should have shown up on the left in your log shelf (you may have to refresh the page). Click on this bucket and then click on the Waves icon to view the test data.

![tian waves example](https://cloud.githubusercontent.com/assets/10930201/25750760/51835fde-3178-11e7-88bb-990d4c3f404a.png)

You will want to step through the Waves tutorial to familiarize yourself with how to use this data visualization tool. Next, view the data in Tiles to see this same data in dashboard form. 

![tian tiles example](https://cloud.githubusercontent.com/assets/10930201/25750738/467128ce-3178-11e7-81de-bec91a142064.png)

You are now ready to start streaming real data from Wunderground and more.

[<< Part 3: How to Use the Wunderground API](Part-3.-How-to-Use-the-Wunderground-API) - [Part 3: A Wunderground Dashboard >>](Part-3.-A-Wunderground-Dashboard)