This article will describe how to take a mix output from an Allen & Heath QU series desk / unit to OBS on Windows using the obs-asio plugin. 

# On the Desk
* Tap the “Setup” soft key
* IO Patch
* Tap USB Audio
* Tap on any of the outputs. I chose the 2 in the bottom left as they are in a nice square. 
* Use the rotary dial on the desk to select your mix output. I recommend one of the stereo outputs. I chose 7-8 because 5-6 are used for something else in my setup. 

![Setup IO Patch USB Audio](https://user-images.githubusercontent.com/11311806/93533112-302e9500-f93a-11ea-909d-0897d01b39f4.jpg)

# On the iPad app
* Tap IO Patch
* USB Audio
* Scroll over to the 2 mix outputs you want to use and under 17 & 18 or whichever outputs you want to use as output. I am using Mix 7-8.

![iPad Mix Output to USB](https://user-images.githubusercontent.com/11311806/93532995-fbbad900-f939-11ea-9afa-1b05d81ba5e9.PNG)

# Windows Setup
* Install the [Qu Windows ASIOTM/WDM Driver](https://www.allen-heath.com/key-series/qu-series/) 
* Plug in the desk using USB B
* Select your QU desk from the A&H Software (If not already selected)

![asio driver copy](https://user-images.githubusercontent.com/11311806/93532631-530c7980-f939-11ea-8b65-60debe00e0c1.png)

* You can change the bitrate if you need to

![asio buffer copy](https://user-images.githubusercontent.com/11311806/93532633-53a51000-f939-11ea-8629-090de2f98421.png)

* Install the plugin from this repo [See separate instructions](https://github.com/Andersama/obs-asio/wiki/Compilation-instructions)
* Open OBS
* Right click on sources in OBS
* Select Add > ASIO Input capture

![select asio input](https://user-images.githubusercontent.com/11311806/93532626-51db4c80-f939-11ea-91a7-fbb3994d3949.png)

* Select “Create New” and give it a name. I called mine “Qu32 Mix 7-8”

![give it a name](https://user-images.githubusercontent.com/11311806/93532629-5273e300-f939-11ea-8845-4ae61a0597ab.png)

* Select “QU Asio Driver”
* Format Stereo (Although you can do 7.1 Surround Sound if you want)
* Choose Channel 17 & 18 (Or whatever you chose)

![selecting channel 17](https://user-images.githubusercontent.com/11311806/93532620-4f78f280-f939-11ea-9547-ac1533885a2d.png)

* Click OK

## If you want 7.1 surround sound

![choosing 71 surround sound](https://user-images.githubusercontent.com/11311806/93532630-530c7980-f939-11ea-83e7-5f869ef06a27.png)

## Advanced Audio Properties
### Input volume
The input volume was too low for me so I bumped it up to +25db.
* Click on the cog icon
* Choose “Advanced Audio Properties”


### Sync offset 
* I had to set the sync offset to 250ms because there’s a delay between my network camera and OBS. You probably won’t need to do anything like this but it’s an option. 


### Listen to what you're recording
* If you want to be able to listen to what you’re recording, you can Select “Monitor & Output” under “Audio Monitoring” and plug in some headphones. Be careful though because if you’re outputting to channels on the desk you’ll experience digital feedback. 

![selecting advanced audio](https://user-images.githubusercontent.com/11311806/93532623-50aa1f80-f939-11ea-87a6-351dcb3a0764.png)
![advanced audio panel](https://user-images.githubusercontent.com/11311806/93532634-53a51000-f939-11ea-99fb-49a55b6efeae.png)
![monior output](https://user-images.githubusercontent.com/11311806/93532628-5273e300-f939-11ea-9bb9-2ba307eed0d1.png)


# Other info / setup options
You can record each input from the desk as separate mix inputs if you want