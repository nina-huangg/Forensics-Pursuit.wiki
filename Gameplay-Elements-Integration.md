# Gameplay Elements 🧰
This section shows how you can incorporate different gameplay elements into your game.

### Toolbox 🛠️
The toolbox design is an integral aspect of our game. It stores the tools and objects that determine how the player can interact with the level. <br/> <br/>
As you can see in the image below, players can toggle between two tabs on the toolbar. <br/>
- The `toolbox` tab contains all the tools (ex. flashlight, fingerprint powder, evidence tape,... etc) that the players can use during both the evidence collection scene and lab analysis scene. 
  - **Deprecated (TBD):** Some tools come in multiple variations. For instance, forensic flashlights are available in different wavelengths, such as UV (365nm), blue (450nm), and green (525nm). The pop-up shown in the image below appears when players click on an expandable tool, allowing them to select from the different variations. 
- The `evidence` tab contains the different pieces of evidence that players have collected. Players can navigate to this tab to review their collection or perform analysis on it in the lab scene. 
<img src="https://github.com/user-attachments/assets/2e2e18ff-b0e0-4665-be6b-c59a83d42ca1" width=300>

- The [Level Template](https://github.com/nina-huangg/Forensics-Pursuit/tree/main/Level%20Template) already has this integrated, and we would encourage you to use that; but if you'd like to try integrating it yourself, further information can be found in inventory.rpy.
- The inventory code can be accessed [here](https://github.com/nina-huangg/Forensics-Pursuit/tree/main/UI%20Assets/Gameplay%20Elements/Toolbox%20Setup) or through `Forensics Pursuit > UI Assets > Gameplay Elements > Toolbox Setup`<br/>
- [Deprecated Guide 2026-05-12](https://www.notion.so/Forensics-Pursuit-Inventory-V2-Guide-1cf2ed3b681e80c5ab35fc02b0e57767) - linked for logging purposes.
- [Deprecated Guide](https://docs.google.com/document/d/1rMiDmbP7p3kRriJYnvZqPol3Vs8KnZPVWPt-nyMTvGg/edit?tab=t.0) - linked for logging purposes.


### Oven Timer ⏲️
An oven is often used in a forensics lab for purposes such as evidence drying, fingerprint development, and sterilization. We've created reproducible oven logic that you can add to your scene. <br/><br/>
<img src="https://github.com/user-attachments/assets/6116a33f-9fb5-479b-9f49-9cd1fafd8023" width=500>
<img src="https://github.com/user-attachments/assets/e519edec-8280-4ab0-932b-251435611d62" width=500>

- Follow this [guide](https://future-gatsby-5e8.notion.site/How-to-integrate-the-oven-1a3c6e09dd7980529bbeda9e81a68c0b) on how to incorporate integrate the over timer design into your game!
- The code referred to by the guide can be accessed [here](https://github.com/nina-huangg/Forensics-Pursuit/tree/main/UI%20Assets/Gameplay%20Elements/Oven%20Setup) or through `Forensics Pursuit > UI Assets > Gameplay Elements > Oven Setup`<br/>

### Generic Timer ⏰
Timers are often needed at different points in your lab analysis scene. We've created reproducible timer logic that you can add to your scene. <br/>
<img src="https://github.com/user-attachments/assets/98d50c80-fdb7-4ac3-b774-8777574807c5" width=500>
- The timer code can be accessed [here](https://github.com/nina-huangg/Forensics-Pursuit/tree/main/UI%20Assets/Gameplay%20Elements/Timer%20Setup) or through `Forensics Pursuit > UI Assets > Gameplay Elements > Timer Setup`<br/><br/>

**Timer usage guide**<br/>
There are three things in the folder that you need to add:
  - timer.rpy  - no modifications need to be made to this file.
  - script_addon.rpy - siphon the code from this file into your actual script.rpy after the code block you want to use it with. TODOs are included for everything you need to modify to get it to work.
  - timer_pictures - a file folder with images for the UI.

[This lab scene](https://github.com/nina-huangg/Forensics-Pursuit/tree/main/Game/ROP%202024/Janet/fp%20lab%20level) has an example of the timer in action (it'll accept values from 7min 50sec - 10min 10sec). Feel free to check that out if you're confused. Here is a link to [play the level](https://itsja.net/ForensicsLabL1Prototype-1.0-web/index.html) and see the timer in action. 


