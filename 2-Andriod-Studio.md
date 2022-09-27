# Andriod Studio Setup
You can start off by installing Andriod Studio from the provided link above in Installation Setup,

once you launch the setup executable you can install Andriod Studio with the default settings. 

With Andriod Studio successfully installed and launched, you can go into the unzipped FTC Robot Controller folder which should look something like this

![image](https://user-images.githubusercontent.com/68248147/191654963-b12b5806-833b-4b7f-8557-51120047b95d.png)

and open it in Andriod Studio. 

If you happen to **get an error saying that you don't have an SDK or you need to enter a path to the android SDK**, you'll have to go back into Andriod Studio, usually by pressing "Cancel" or force closing the window and reopening it, once you reopen or once it shows the Andriod Studio window, go to **File => Settings => Appearance & Behavior => System Settings => Android SDK** which you'll find here: 

![image](https://user-images.githubusercontent.com/68248147/191657237-03661e08-8bae-41e5-b213-5e351107511f.png)

Once you're on the Andriod SDK settings page, you'll see something like this (Your window will differ from mine)

![image](https://user-images.githubusercontent.com/68248147/191657383-a63f78ac-63da-4762-8959-4d5353663294.png)

Press the button that says "Edit", press that and another window will pop up
![image](https://user-images.githubusercontent.com/68248147/191657583-dfd760e5-4578-474b-b44e-bc12d1079171.png)

Make sure "Andriod SDK" Is checked off at the box, then press **Next**, and **Next** again until you're at the license agreement page
![image](https://user-images.githubusercontent.com/68248147/191657692-6bc643c7-2237-4f3a-b909-8e61720ec8b9.png)

Read and accept the terms and conditions shown, and after doing that, the needed Andriod SDK is installed. 

Once it's done downloading, you'll get this screen, just press "Finish"
![image](https://user-images.githubusercontent.com/68248147/191657922-0d4f18a7-0814-4646-b631-77f12a884285.png)

After you press Finish you're back to the Andriod SDK window, you'll have to install the package **Andriod 10.0 (Q)** shown below, since that's the OS the phones, driver hubs, and control stations are on. Then press "OK" then confirm the change.

![image](https://user-images.githubusercontent.com/68248147/191658136-ddcca865-0773-49e5-9785-5fb4a35b15b6.png)
![image](https://user-images.githubusercontent.com/68248147/191658329-63008c96-54ec-439a-949a-7d11db4927d5.png)

Congrats, you've installed and configured Andriod Studio for FTC, onto the next part. 

# Code Configuration 

For the next part, you'll need the FTC Robot Controller file that you unzipped a while back. On Andriod Studio you'll need to open the folder, to do so, go to **File > Open** and find the folder, and press "OK". Once you selected and opened the folder, you'll get a warning saying "Trust and Open Project 'FtcRobotController-master'?", you just have to press "Trust Project" and open it on "This Window".

After that, you'll need to sync Gradle, in which a little bar near the top of your screen along with a button that says "Sync Gradle", which you should press. 

Once Gradle is done syncing, you'll have a window looking like this 
![image](https://user-images.githubusercontent.com/68248147/191659214-81243765-d1a4-4958-bd9f-99434bb54f8d.png)

And maybe a little popup looking like this in the bottom right corner

![image](https://user-images.githubusercontent.com/68248147/191659306-524c627f-9634-4094-bd37-cd0ac74ae15d.png)

If you do see the message, press "upgraded", once you do that you'll be greeted with 

![image](https://user-images.githubusercontent.com/68248147/191659408-c309ffde-df3b-441a-bb5c-beb765726b95.png)

Press Begin Upgrade. Once you do that, on the bottom half of your screen, you'll see this 
![image](https://user-images.githubusercontent.com/68248147/191659498-a6981958-ca28-4dad-9d59-02bcda6ff668.png)

Make sure that you have both **Upgrade** and **Recommended steps** checked. After you have done that, press the bright blue button "Run selected Steps". Don't worry if some of the Recommended steps don't disappear from the bottom left corner. Your screen will look like this afterward. Now that's finished, you can minimize it by pressing the minus near the top right of the window. 
![image](https://user-images.githubusercontent.com/68248147/191659777-93c950e5-3a86-4eba-8c15-444f249ab6c1.png)

You can now take a look at your project directory found here 
![image](https://user-images.githubusercontent.com/68248147/191659993-f7cee74d-d00e-4464-9438-a1b3f1108fec.png)

The folder you'll be using the most is the folder called **TeamCode**, you can double-click on the folder and open Java inside the TeamCode folder, it should look like this 

![image](https://user-images.githubusercontent.com/68248147/191660184-86663837-ace7-4096-9f85-c8816b25d181.png)

The place you'll be keeping your Opmode and autonomous files is inside **org.firstinspires.ftc.teamcode** or **org > firstinspires > ftc > teamcode**

To create a new file, you'll have to right click on **org.firstinspires.ftc.teamcode**, and then it'll bring up a menu, look at the top and hover over "New", it should look like this 
![image](https://user-images.githubusercontent.com/68248147/191660646-0c1b1e9b-5307-4a9c-af34-2c5dad655571.png)

Now you can move your cursor over to "Java Class" and enter in your file name. 

Now your window should look like or similar to this
![image](https://user-images.githubusercontent.com/68248147/191660827-ac27bffc-0840-48c7-aa3e-4c57a27fa173.png)

One thing you'll have to change is the ```public class <class_name> {}``` to ```public class <class_name> extends LinearOpMode {}```, it'll throw an error, so you'll have to add 
```
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
```

below ```package org.firstinspires.ftc.teamcode;``` which should look like 
![image](https://user-images.githubusercontent.com/68248147/192422764-049c49d9-586d-4978-809d-f872b7d79786.png)

Depending on if you want to create an OpMode or Autonomous mode you'll have to use the following for the control hub to know which is which:
`@TeleOp` or `@Autonomous` below the imports, you can also add metadata like for example: `@TeleOp(name="name", group="Iterative Opmode")`, or just leave it as @TeleOp

# Deploying the code to the robot

Once you've made your code for the robot, the next thing to do is to deploy the code to the REV control hub, you *can* deploy the code to an android moto phone, though through my testing it hasn't had any successful outcome. 

To deploy the code, you'll have to connect your computer **to the REV control hub** by a USB C cable, once you connect and android studio shows that you connected, you can press the play button right next to where Andriod Studio shows the devices at the top 

![image](https://user-images.githubusercontent.com/68248147/192423458-f993b5ff-2d15-41db-b6ba-aa8c11028323.png)

Deploying the code will take a bit, but at the bottom right corner, right next to the event log it'll show the status of the installation. 
