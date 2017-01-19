Visual component of SDSS of the plugin strives for simplicity and maximized recognition for the user. To achieve this we mostly referred to the publication of "Universal Principles of Design" by Lidwell, Holden and Butler (2003). The authors discuss multiple pitfalls and pointers for designing products focusing on visualization. In the following sections we will explain the elements of the user interface connect to this theory and how the most important parts of it were coded.  
##Style and aesthetics
As discussed earlier, our SDSS aims for a character and aesthetics of a game. This is because it can fall into the market of the hyped real-time (real-world) role-playing games. If we look at what is available now, we could distinguish 2 main types, which also clearly influence the aesthetics and the pallet of the app. The first one focuses mainly at the entertainment (e.g. [Ingress](https://www.ingress.com/), [Cheapshot](http://cheapshot.co/),[ Zombies,Run!](https://zombiesrungame.com/)), while the second at learning new skills/habits (e.g. [Habitica](https://habitica.com/static/front), [Duolingo](https://www.duolingo.com/)). Looking at the general picture, the two groups also differ in the choice of pallet:  
_The interface of Zombies, Run!_  
![Zombies, Run!](http://www.windowscentral.com/sites/wpcentral.com/files/postimages/6925/Zombies%20Run%20Screens.jpg)  
_The interface of Duolingo._  
![Duolingo](http://lifehacking.nl/wp-content/uploads/duolingo-screengrab.png)  

As for the first group, all of the cases were primarily dark, whilst the second group made use of a lot of white and off-white tones. What unifies them all is the usage of saturated, bright colors for the highlighting and icons. This could be explained by common attitudes towards these pallets: "de-saturated, dark colors are perceived as serious and professional; and saturated colors are perceived as more exciting and dynamic" (Lidwell et al., 2003, p. 38). Due to this, our SDSS makes use of both, depending on the subject of the screen. However, looking at the dominant colors, bright and saturated prevail:  
_The color pallet of WTH_  
![ColorPallet](https://s28.postimg.org/3xpkfauvx/Asset_28_1.png)  
First reason for this is the seek for excitement. Second - that the map-canvas was expected to be in de-saturated, pastel colors. This meant that using white and off-white for screens was not an option on the main map view: that would have decreased the highlighting effect. Consequently, same colors had to be used in other screens to ensure continuation. Regarding the contrast, most of the writing and icons have the inverse values in saturation or brightness (e.g. 100% cyan background would have writing of all 0% CMYK). 
  
## Events and recognition
* Iconic representation: recognition over recall(Anita Graser reference)
* Chunking (only 3 sorts of event priorities): Hick's Law (showing the least)
* Progressive disclosure
* Inverted pyramid (sorting)

## Interacting
* Confirmation (do you really want to do this?)
* Constraint (filtering)
* Errors (what is wrong and how to fix it)
* Speed and response
* Feedback

## How to code it?