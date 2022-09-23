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
![image](https://user-images.githubusercontent.com/68248147/191661425-2f260fe1-717f-4103-9af0-f5c57694cbca.png)

Depending on if you want to create an OpMode or Autonomous mode you'll have to use the following for the control hub to know which is which:
`@TeleOp` or `@Autonomous` below the imports, you can also add metadata like for example: `@TeleOp(name="name", group="Iterative Opmode")`, or just leave it as @TeleOp