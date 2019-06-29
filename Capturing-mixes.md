* The obs-asio plugins allows capture of audio **inputs** of your ASIO device.
* It's a common misunderstanding that outputs of an asio device can also be captured.
* In general it's not possible to achieve that. Some asio devices do allow that capability though (ex: Behringer XR18).
* One workaround is to use `virtual asio audio drivers` provided by DAWS such as Reaper or FL Studio.
* The following tutorial explains how to use [Reaper](http://reaper.fm/download.php) to that end.

0. Install Reaper and **make sure** ReaRoute is ticked in the install options (it's optional by default).
1. Create tracks and make your mixes in Reaper.
2. On the track you want to capture with obs-studio, click on the `Route` button  
![route](https://i.imgur.com/Qtc8dtU.png)
3. The Route panel appears.
![panel](https://i.imgur.com/2jwWecv.png)
4. Select the dropdown Menu `Add new hardware output...`.  
Add a Rearoute output (in the screenshot, it's a stereo output to ReaRoute 3+ reaRoute 4).
![dropdown](https://i.imgur.com/OCbKW9d.png)
5. In obs-studio, create an `Asio Input` source
![source](https://i.imgur.com/2axIWwM.png)
6. Select the ReaRoute channels 3 and 4
![channels](https://i.imgur.com/6UG4JET.png)
7. Check that audio is streaming from Reaper to obs-studio in the volume meter:
![meter](https://i.imgur.com/SuPkF6a.png)
