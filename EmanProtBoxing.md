# eman2 - boxer

This protocol provides a wrapper around EMAN2 **e2boxer(_old).py** programs. This protocol support both "old" interactive EMAN2 boxer that implements manual, SWARM and Gaussian convolution pickers and a "new" EMAN2 (2.21+) boxer that besides reference-based methods also includes a new neural network picker.

**Important:** The original SWARM algorithm is based on template-matching, where the template is a rotational average of several (translationally aligned) manually picked particles. While this usually works for more or less spherical particles, you might have problems picking elongated ones. Also, **make sure your contrast is white on black** (particles are white), otherwise boxer will not work!

The key parameters are particle size, picking threshold (cross-correlation metric) and proximity threshold (minimal distance between particles). Other advanced parameters are quite self-explanatory, you can hover the mouse over any of them in EMAN2 interface to see the help message. EMAN2 recommends the box size **1.5–2.5 times larger** than the maximum dimension of the particle to perform accurate SSNR (spectral signal to noise ratio) estimations. There is a full discussion on box size issue and a list of good sizes in the [online documentation](http://blake.bcm.edu/emanwiki/EMAN2/BoxSize). However, remember that the box size can be modified during particle extraction.

## Old e2boxer interface

After you launch the protocol, 4 windows should open:

- control panel - the main e2boxer_old.py window with control parameters
- micrograph display window - shows the full micrograph
- particle display window - (with nothing in it) will eventually show the selected particles
- micrograph thumbnails - this will only appear if you selected 2 or more micrographs as input. Clicking on one of them will select the current image to be boxed.

The particle picker has 4 modes of operation:

* Manual - you manually select each particle
* Erase - to mark large regions of the micrograph which should be excluded from automatic picking
* Swarm - default semi-automated picking mode. Select a few reference particles, and it will select others. The more references you select, generally the better it will do.
* Gauss - described [elsewhere](http://sparx-em.org/sparxwiki/e2boxer)

Select **Swarm** picking mode (default), and start by manually selecting 2-3 particles (black boxes). You should see many other boxes appear automatically (green boxes). The more manual references you pick, the better the automatic selection should become. Some particles may cause the picker to become too liberal. In this case, generally picking a few more references manually will help.

- The _Particle Diameter_ parameter is quite important. This is not the same as box size. If you are having troubles getting good Swarm results, try changing this parameter. You can also change the method to _More Selective_ to get fewer particles.
- You can delete 'bad particles' by holding down _Shift_ and left-clicking on them. This includes particles that were automatically selected. If you delete one of the references you selected, it will update the auto-picking results.
- Bad particles or boxes that contain just noise can be damaging to your reconstruction, as they permit noise/model bias to become stronger. It is much better to miss a few good particles if it permits you to exclude obvious 'bad' particles.
- One caveat to the above, if the good particles that get excluded are all in one orientation, that would be bad
- When picking particles, it can sometimes help for purposes of more accurately centering and identifying particles, to use a box size _smaller_ than the final size you plan to use for processing. This is absolutely fine. You can use whatever box size you like during the picking process. You can change the final box size to be used for extracting particles in later steps. 

<img src="images/01.e2boxerGUI.png" width=1000>

Fig. 1. GUI interface of e2boxer_old.py

To pick a particle, use _Left_ mouse button to click on it. You can adjust particle position by clicking on it and dragging the mouse. To remove a particle use _Shift + left click_. To zoom in and out of the micrograph, use the mouse wheel. To shift/move the micrograph area use _Right click + drag_.

After you are finished, click on _Done_ button in main e2boxer window, then Scipion window will pop up to confirm whether you want to save the coordinates.

## New e2boxer interface

There is still no tutorial available for new boxer on the official EMAN website, you will have to figure it out yourself. However, there is a [tutorial](https://blake.bcm.edu/emanwiki/EMAN2/Programs/convnet_pickparticle) on how to use neural net picker mode.

<img src="images/02.e2boxerGUI_new.png" width=1000>

Fig. 2. New boxer interface.

## References
1. Tang et al. (2007). EMAN2: an extensible image processing suite for electron microscopy. JSB, 157 (1): 38 - 46.