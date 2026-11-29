# adeck

a local stream deck for the desk but it is an arduino uno r4 wifi with a 2.4 inch ili9341 touch screen. you set six keys in a web app on your pc then the board shows them and when you tap a key the pc runs that app or command.

you can make a few profiles switch themes and pick a sleep screen. the active setup is saved on the board in eeprom so it comes back after unplug or reset.

there is also a hosted web page for people who do not have the board. they can press try anyway and look around. the real pad still needs the uno on usb.

## here is the demo
[youtube link](https://youtu.be/hYH821wEFZI)

![adeck-demo](docs/screenshots/dashboard.png)

## install

- download the zip and extract the folder to somewhere easy like the desktop
- open the extracted folder you should see setup adeck.bat and start adeck.bat
- plug in the uno r4 wifi with a data usb cable and close arduino serial monitor if it is open
- double click setup adeck.bat and wait until it says adeck is ready
- setup makes the python stuff flashes the board if needed and puts an adeck icon on the desktop
- after that just open the adeck desktop icon or start adeck.bat you do not run setup every time
- if something fails open adeck-control.bat and pick check system or install / repair

## how to use

- after install the web app opens at http://127.0.0.1:8765
- pick a profile on the left then click the slot you want to fill. there are six slots top left is 1 then across and down
- the app list is fetched from this windows pc so installed apps show up on their own. click add and pick one
- you can also type a command yourself like notepad or explorer or git status
- git commands work the same way. put git status git add git commit git push or git pull on a slot then tap that key on the tft
- set the label you want on the screen and a color if you like
- press save so the board gets the new layout
- tap that key on the tft and the pc runs it

## tft themes

### space
the default background is space. dark screen with drifting stars behind the keys.
![Space Theme](docs/screenshots/space.png)

### cat
a small pixel cat that walks the empty gaps around the keys.
![Cat Theme](docs/screenshots/cat.png)

### bee
a honeybee flies around the screen and lands on top of your selected app icon.
![Bee Theme](docs/screenshots/bee.png)

## appearance

this section changes the web app colors only, not the screen itself.
- classic (normal adeck colors)
- red and red (dark panels with red accents)
- code cactus (cream page with rose selection)
- oled (pure black and dark blue)

## sleep

- the tft goes to sleep after you leave it alone. pick 30 seconds, 1 minute, 5 minutes or never.
- touch anywhere on the screen to wake it up.
- black screen is the default mode.
- custom image lets you upload a png or jpg to display while it sleeps.

## hardware used

- windows 10 or 11
- arduino uno r4 wifi
- 2.4 inch ili9341 tft with resistive touch
- a data usb cable (not a charge-only one)

## features

- **six keys** in a 3 by 2 layout
- multiple profiles saved locally
- automatically detects installed apps on your windows pc
- supports git commands (status, add, commit, push, pull) directly from the screen
- labels, colors, and icons sync instantly over usb
- three tft themes and four web appearances
- sleep timeout with custom image support
- rotate display support
- hosted page so others can view it without the board

## Ai Disclosure
i used a little ai help for pixel alignment and improving touch response during development

- btw i journaled and devlogged this project properly on stardance, though it got rejected there since i shipped it as a hardware project: https://stardance.hackclub.com/projects/25723
