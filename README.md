# ADeck

i was thinking of making something like a hackpad, but i wanted something unique, simple, and easy to assemble so anyone could build and try it without doing heavy hardware design (low effort lol). so i decided to build this using an arduino uno r4 wifi with a 2.4 inch ili9341 touch shield that mounts straight on plus a normal custom 3d enclosure i designed on onshape. for now i kept a 3x6 layout because it felt practical for the screen and actually useful for the apps i use and everything is customizable through a web app i built mostly python and web dev stuff here and right now it only works on windows, not on mac and linux

it works as the currently selected deck is stored on the board (in eeprom) and reloaded following disconnection and or restart and the web app sends the key configuration to a local python backend running on the pc, which communicates with the arduino through usb serial and then arduino updates the tft display and detects touch input then sends the selected key id back to python

then after python matches that key id with its saved app path or command and executes it on windows and for those without a board there is also a web site where they can click try anyway to explroe however and the real board still requires connection to the uno via usb

i used a little ai help for pixel alignment and improving touch response during development


see here:
[youtube video](https://youtu.be/hYH821wEFZI)

![adeck-demo](docs/screenshots/dashboard.png)
![space theme](docs/screenshots/space.png)

## install

first download and expand a folder to a continent location then open that folder now you will see two files called setup adeck.bat and start adeck.bat so plug in your uno r4 wifi using a data usb cable and if the arduino serial port is opened so close it then after double-click on setup adeck.bat and wait for the message adeck is ready to appear


this will creates the relevant python components and places an adeck icon on your desktop subsequent uses simply involve opening the adeck icon or running start adeck.bat you do not need to run setup adeck.bat again and if problems occur then open adeck-control.bat and select either check system or install repair

## how to use
web interface will open at [http://127.0.0.1:8765](http://127.0.0.1:8765)

soo select a deck from the left hand side and click on one of six postions top-left is position 1 and then continues across and down, then apps recognised on your pc will apear and you can then click ‘add’to select an app, alternativly you can enter comands such as notepad, explorer and git status and git commands can also be used enter git status, git add, git commit and git push and  it pull onto one of the postions and then click on that position  on the tft to excute

after that define both text and colour for that key then click save to send the updated infomation to the board and then finally click on that key on the tft to excute it on your pc

## features are

- six keys for icons, apps and commands
- multiple decks presets with there own themes and sleep display
- automatic recogniton of apps instaled on your windows pc
- git commands (status, add, commit, push and pull) can be used through it
- key text, colours and icons are instntly can be costomised
- three tft themes and four web interface styles
- sleep  mode with custom image option
- suport for rotating the display
- web site to allow others to view without posessing a board

## part of look
**Appearance**

- **classic** – standrd adeck colours
- **red and red** – dark backgounds with red highlites
- **code cactus** – cream backgound with rose-colord selections
- **oled** – black and dark blue
only the web interface is afected by these options – the actual dispaly remains unafected


**Tft themes**

- **space** which is defalt theme, a dark backgound with moving stars behind the keys

- **cat**  a small cat moves arond the areas betwen the keys

- **bee**  a honey bee flies around and perchs on your chosn app icon


## sleep mode
the tft enters sleep mode when you stop interracting with it options are 30 seconds, 1 minute, 5 minutes and never and to re-awaken it simply touch any part of the tft and by defult a black screen is shown and there is a custom image alows you to upload both .png and .jpg images to be shown when in sleep mode

## and yeahh
no external wiring needed the tft shield mounts directly on top of the arduino headers with zero jumper wires and connects to your pc over a data usb cable

components, prices and buying links are in [`bom.csv`](bom.csv)


and one more last thing, i journaled and devlogged this project properly on stardance, though it got rejected there since i shipped it as a hardware project: https://stardance.hackclub.com/projects/25723
