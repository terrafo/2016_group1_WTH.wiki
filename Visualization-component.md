Visual component of SDSS of the plugin strives for simplicity and maximized recognition for the user. To achieve this we mostly referred to the publication of "Universal Principles of Design" by Lidwell, Holden and Butler (2003). The authors discuss multiple pitfalls and pointers for designing products focusing on visualization. In the following sections we will explain the elements of the user interface connect to this theory and how the most important parts of it were coded.  

##Style and color
As discussed earlier, our SDSS aims for a character and aesthetics of a game. This is because it can fall into the market of the hyped real-time (real-world) role-playing games. If we look at what is available now, we could distinguish 2 main types, which also clearly influence the overall style of the app. The first one focuses mainly at the entertainment (e.g. [Ingress](https://www.ingress.com/), [Cheapshot](http://cheapshot.co/),[ Zombies,Run!](https://zombiesrungame.com/)), while the second at learning new skills/habits (e.g. [Habitica](https://habitica.com/static/front), [Duolingo](https://www.duolingo.com/)). Looking at the general picture, the two groups also differ in the choice of pallet:
  
_The interface of Zombies, Run!_  
![Zombies, Run!](http://www.windowscentral.com/sites/wpcentral.com/files/postimages/6925/Zombies%20Run%20Screens.jpg) 
 
_The interface of Duolingo._  
![Duolingo](http://lifehacking.nl/wp-content/uploads/duolingo-screengrab.png)  

As for the first group, all of the cases were primarily dark, whilst the second group made use of a lot of white and off-white tones. What unifies them all is the usage of saturated, bright colors for the highlighting and icons. This could be explained by common attitudes towards these pallets: "de-saturated, dark colors are perceived as serious and professional; and saturated colors are perceived as more exciting and dynamic" (Lidwell et al., 2003, p. 38). Due to this, our SDSS makes use of both, depending on the subject of the screen. However, looking at the dominant colors, bright and saturated prevail:  

_The color pallet of WTH_  
![ColorPallet](https://s28.postimg.org/3xpkfauvx/Asset_28_1.png)  

First reason for this is the seek for excitement. Second - that the map-canvas was expected to be in de-saturated, pastel colors. This meant that using white and off-white for screens was not an option on the main map view: that would have decreased the highlighting effect. Consequently, same colors had to be used in other screens to ensure continuation. Regarding the contrast, most of the writing and icons have the inverse values in saturation or brightness (e.g. 100% cyan background would have writing of all 0% CMYK). According to Lidwell et al., having 70% difference in contrast is sufficient for optimal legibility. Moreover, we chose font sizes of 11-14pt (fonts: Impact(headers), Roboto(text/captions))  for main text and 9pt for captions. However, the text is not the only tool to help the user orient in the SDSS: in the following section we will discuss the use of icons and pictures.
  
## Events and recognition
According to Lidwell et al. (2003, p. 152), pictures are easier to recognize than words. On top of that, quite some of them, icons, are used so often in user interfaces, that their function is immediately recognized. Due to this fact, majority of the icons used in WTH are actually re-used (below: _2-3: GoogleMaps, 4-5: Android Default, 1&7: edited GoogleMaps_). Although, the only icon(6) that is new for the user is constantly repeated as it is also the logo of the app: it represents the "Team Screen".
[![Asset 29 1.png](https://s25.postimg.org/vpcajlqkv/Asset_29_1.png)](https://postimg.org/image/4ridhv5xn/)  

As the icons are not necessarily of the usual colors, we chose to put them in a context with which they are associated. In other words, we chose to use GoogleMaps styling for the base-map. With all these elements we hoped to increase the response time.

Despite that effort, the biggest factor in reaction time is actually dependent on Hick's Law. This concept proposes that the more options there are, the more time it will take to decide. This is very relevant in massive catastrophes, where the amount of events could be too much to handle. To solve this, we propose sorting events in the principle of reverse pyramid. For this we use the priority attribute: this in the final interface is represented in a color scheme red-orange-green, with red as the most important. To fully make use of this, we should also sort events in the "Event List" by priority. This was not implemented due to the lack of time. Another improvement to reduce the number of events shown is to limit the event amount (selecting the most important first). But finally, to really make this application effective, we should make use of the filters which would be based on the tool/skills compatibility and travel time restrictions. The basis for this can be already be seen in the data we generated, but the final implementation did not happen as we ran out of time. 

## Frustration and feedback
The discussed filtering function can be identified as a constraint: it limits the user actions available on the system (Lidwell et al., 2003). However, this is not the only suppression the user can experience. In the final version of the interface restraints manifest in error message format. One of such is the team screen: to access it you first need to join an event:  
[![error.png](https://s25.postimg.org/9rftptbkf/error.png)](https://postimg.org/image/ubknoarbf/)  

Nonetheless, we merely have 2 error messages, as they can become a great source of frustration. The same counts for the speed of loading. Therefore, as discussed in chapter "Data Component", we chose to use a raster file as the final base-map. To further counter negative feelings and keep the user motivation, he has to be able to get feedback. In WTH this is implemented in two forms: level/experience system and event history. To further increase the effects of these elements, one could consider either giving real-world rewards (e.g. discounts, free meals), adding activity streak functionality or making users compete between each other. 

## How to make it?
To start making this, you first have to define the interface in QtDesigner: in our case we had 4 levels of screens, with buttons and labels being in layer 4 (lowest)