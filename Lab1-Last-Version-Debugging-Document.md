Mobile Lab1 Last Version Addition Document
September 15
Alex Sun


Problem fixed:

1.Fixed the short layout of stack view and image size in scroller view on all different iPhone types using “vary for Trails”.
2.Fixed “image view” in x position width in wider types of iPhones like iPhone 8, in case to show the picture in the middle of the screen.
3.Fixed the image scrollable direction problem in parts of the types of iPhones by setting image view -- “Content Mode” to Aspect Fit.

Problem left:
1.Conflict constrains in “More detail view controller” cannot solved since parts of the constrain is hard coded, but will not affect the normal operation.

Video Introduction tips:
1.Since the relocating of the different types of layout, some types of iPhones cannot load all the buttons on the screen which need to scroll up the view to show them all. Like the picture below. 
In the video, we could introduce the whole screen scroll function to let the users view all the informations of this page.
