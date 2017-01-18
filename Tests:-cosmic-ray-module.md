# The problem
The current cosmic ray removal module is too aggressive, especially in data with a very narrow PSF (e.g. arc lamps, or data taken with the new detector, installed in early 2016). Running the Clean Cosmic Ray routine on these data produce artificial holes at the position of the brightest emission lines. 

Example from a September 2016 Kbb/50 mas arc lamp, after running Clean Cosmic Ray but before assembling into a cube (e.g. data are still in their original 2D form). The dark holes at the position of several bright emission lines were produced by the Clean Cosmic Ray module erroneously clipping these emission lines:
![](https://cloud.githubusercontent.com/assets/2926089/22057183/adfc41ce-dd07-11e6-9ed5-d415cce90a92.png)

And the bad pixel mask, from the same and showing the same region of the 2D detector. The dark spots indicate pixels that have been marked as bad, mostly by the Clean Cosmic Ray module. These correspond with the dark holes in the previous image:
![](https://cloud.githubusercontent.com/assets/2926089/22057202/c5d00ace-dd07-11e6-8fe1-f3b5b4c2d4ed.png)

This clipping of bright emission lines propagates into the reduced cube spectra. Below is the cube produced from the above data. The top section shows a channel map of the entire cube, centered on the peak of a bright emission line. The bottom section shows the spectrum at a single spaxel (indicated in green in the channel map). The peak of the emission line has been removed by the Clean Cosmic Ray:
![](https://cloud.githubusercontent.com/assets/2926089/22057476/ea416186-dd08-11e6-86ec-e01c25c7acff.png)
