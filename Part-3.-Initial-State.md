<img width="125" src="https://www.initialstate.com/images/initialstate-stack-medium.png" align="left">


We want to stream all of our weather data to a cloud service and have that service turn our data into a nice dashboard that we can access from our laptop or mobile device. Our data needs a destination. 

We are going to use [Initial State](https://www.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Arduino%20Tian%20Weather%20Hub%20-%20%5BSU%5D%20-%20Initial%20State%20webpage).

### Step 1: Register for Initial State Account
Go [here](https://api.init.st/auth/#/register/?client=https:%2F%2Fiot.app.initialstate.com%2Fcb%2Fauth?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Arduino%20Tian%20Weather%20Hub%20-%20%5BSU%5D%20-%20Sign%20up) to create a new account.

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

You are now ready to start streaming real data from Dark Sky and more.

[<< Part 3: How to Use the Dark Sky API](Part-3.-How-to-Use-the-Dark-Sky-API) - [Part 3: A Dark Sky Dashboard >>](Part-3.-A-Dark-Sky-Dashboard)