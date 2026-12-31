# adeck

a local deck which is actualy an arduino uno r4 wifi with 2.4 ili9341 touch dispaly displays six keys which you defne using a web interface on your pc pressing any key causes the pc to excute the relevant app or command sevral different decks can be defined each with there own  theme and sleep display the curently selected deck is stored on the board (in eeprom) and reloded following disconecton and or restart

for those without a board there is also a web site where they can click try anyway to explroe however and the real board still requries connection to the uno via usb

## and yeahh
no external wiring needed the tft shield mounts directly on top of the arduino headers with zero jumper wires and connects to your pc over a data usb cable

components, prices and buying links are in [`bom.csv`](bom.csv)



## demo
see here:
[youtube video](https://youtu.be/hYH821wEFZI)

![adeck-demo](docs/screenshots/dashboard.png)

## install

- download and expand a folder to a convinent location (for example, your desktop) then open that folder – you will see two files caled setup adeck.bat and start adeck.bat
- plug in your uno r4 wifi using a data usb cable and, if opend, close the arduino serail port
- double-click on setup adeck.bat and wait for the mesage adeck is ready to appear
- this creates (or updates) the relevent python components and places an adeck icon on your desktop subseqent uses simply involve opening the adeck icon (or running start adeck.bat) you do not need to run setup adeck.bat again
- if problms occur then open adeck-control.bat and select either check system or install repair

## using

- folowing installation, a web interface opens at http://127.0.0.1:8765
- select a deck from the left hand side and click on one of six postions – top-left is position 1 and then continues acros and down
- apps recognised on your pc will apear and you can then click ‘add’to select an app
- alternativly you can enter comands such as notepad, explorer and git status
- git commands can also be used enter git status, git add, git commit and git push and  it pull onto one of the postions and then click on that position  on the tft to excute
- define both text and (optional) colour for that key
- click save to send the updated infomation to the board
- click on that key on the tft to excute it on your pc

## features

- six keys (in 3×2 format)
- multple decks
- automatic recogniton of apps instaled on your windows pc
- git commands (status, add, commit, push and pull) can be used from the tft
- key text, colours and icons are instntly updated via usb
- three tft themes and four web interface styles
- sleep  mode (with custom image opton)
- suport for rotating the display
- web site to allow others to view (without posessing a board)

## looks

only the web interface is afected by these options – the actual dispaly remains unafected
- classic – standrd adeck colours
- red and red – dark backgounds with red highlites
- code cactus – cream backgound with rose-colord selections
- oled – black and dark blue

## tft themes

### space
defalt theme – a dark backgound with moving stars behind the keys
![space theme](docs/screenshots/space.png)

### cat
a small cat moves arond the areas betwen the keys
![cat theme](docs/screenshots/cat.png)

### bee
a honey bee flies around and perchs on your chosn app icon
![bee theme](docs/screenshots/bee.png)


## sleep

- the tft enters sleep mode when you stop interracting with it options are 30 seconds, 1 minute, 5 minutes and never
- to re-awaken it, simply touch any part of the tft
- by defult a black screen is shown
- custom image alows you to upload both .png and .jpg images to be shown when in sleep mode

## hardware

- windows 10/11
- arduino uno r4 wifi
- 2.4” ili9341 touch tft
- data usb cable(not just a charing cable)

## ai disclosure

i used a little ai help for pixel alignment and improving touch response during development

- btw i journaled and devlogged this project properly on stardance, though it got rejected there since i shipped it as a hardware project: https://stardance.hackclub.com/projects/25723
