Welcome to the ScreenSaverQT wiki ('ω')!  
Continuation of my old Java version of this App to C++ QT.

<p align="center">
  <img src="https://user-images.githubusercontent.com/65301407/171037104-403d9c27-7441-4845-b972-db83597892df.png" alt="APP Image"/>
</p>

### Functionalities :
- Put the computer on Standby mode. 
  * Standby or Hibernate Mode
- "Turn off" the screen. 
  * Stop sending images to the screen which will result in most of the screen to enter standby mode
  * Turn on after any kind of input
- display a blackscreen. 
  * Only usefull if your screen is OLED or of the same kind or again if the button to turn off your screen desn't work
    + it can happen some time when other app create event (MAJ of Firefox for exemple)
- (NEW) Display a semi-transparent screen that simulate the luminosity functionality of a laptop.
  * it can be adjust to a certain level of darkness. (from 0 to 200 with max of 256)

### Configurations :
- You can now choose to hide any button you want 
  * NOTE: hidding all the buttons will open an invisible windows
- Most of the old app configuration have been keep 
  * but they have been changed and/or renamed

### The app is now fully frameless \( ﾟヮﾟ)/,
- to move the APP, you can grab any none activable object (the Titles) to move the app where you want
- to resize the APP, push CRTL to show a frame to resize the app
- to close the APP, push CTRL and ESC to quit

### RAM :
- 15 Mo with all the button display ( ◡̀_◡́)ᕤ
  * 30Mo or more with the Java version (JDK8) with all java arguments 
  * and 35Mo or more without then and even more with a script actif
    + and Buttons images not smoothed correcly
- 40 Mo with a script actif
  * will go back to the previous value after the app is refocused