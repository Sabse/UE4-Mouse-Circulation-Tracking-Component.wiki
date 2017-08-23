This repository shall offer a feature to Unreal Engine 4.17 (and higher) developers to add some physical challenge to their games.

## What it does
I offer you a simple ActorComponent. Its function is to track the actual mouse position on the screen, and, by doing some simple calculations, translate mouse circulation to object rotation.  
This repository contains a full working UE project. Go ahead and test it!

## Usecases
I used this feature to setup a simple screwing mechanic.  
In our game "Fix This Please" (will be released on itch.io in August 2017) for example there is a machine where a screw is loose. The players challenge then is to tighten the screw by clockwise circulating the mouse on the mouse pad.  

## Do's & Dont's
To offer a wonderful experience to your players I recommend you to setup this feature in combination with other functions.
1. If there are other functions bound to your mouse movement, e.g. First-Person-Camera-Control you should lock them while this is active.
2. You should implement one more interaction before this component is active. Just like we did with our screwing mechanic: The Player first needs to interact with the screw by pressing "E". After that the characters Look- and Movement-Control gets locked and then the RotationComponent is active. 
3. Provide hints to your players since this is no common game mechanic. You need to teach first.

## Known Issues
We ran into a big bug while developing "Fix This Please". Like any other game we also use Widgets with Buttons. To use Buttons you need to change the Input Mode Behaviour within the PlayerController. Like: Game and UI only, UI only etc.  
This component only works with Input Mode Game only, else the Engine kind of strangely captures the mouse cursor to a position on the screen and no more new coordinates can be tracked.