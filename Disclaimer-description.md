### Project description:

As of LoL version 12.23.1 champion icons on the side are overlaid by the champion swap indicator which was previously present as a button on the bottom right of the champion picture. LOS application has no direct communication with LoL Client and bases its display features on raw LoL Client window capture information which has now been smeared with swap indicator. This complicates thigs a lot since there is no constant player position in champion select and for the images overlaid by the swap indicator there has to be a completely different set of images to compare to in order to find the right information to display.

It is not impossible to make a workaround but it does require a decent amount of attention. As long as I can find or generate the swap indicator overlay picture and then test it a lot in different offsets, different percentages of opacity and different scale, I can make it work. In my use of OpenCV and its image comparison I find it very fragile with a lot of false positives if the pictures are not near perfect in similarity. Having said that I am sorry for this inconvenience.

Here you can see the before and after the version 12.23.1 picture of the LOS application in function.
<p align="center">
  <img src="https://user-images.githubusercontent.com/97812292/206128782-e3e74991-dd97-474d-b2a6-079d3b5e184c.PNG" />
  <img src="https://user-images.githubusercontent.com/97812292/206128799-2194c4e5-92b0-48f4-b9ee-6d7cfb948588.PNG" />
</p>
![Picture After]()
