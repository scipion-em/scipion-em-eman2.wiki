# eman2 - sparx gaussian picker

This protocol provides a wrapper around Gaussian based automatic particle picker implemented through SPARX (but shared with EMAN2). While it is possible to use this picker interactively through [eman2 - boxer](EmanProtBoxing) protocol by selecting _Gauss_ mode in main e2boxer window, a separate protocol for this picker was created in Scipion to be able to run fully automatically. This protocol does not provide a GUI interface for the picker, however there are wizards available for all parameters, that will launch the picker so you could see the results almost immediately. The key parameters for the picker are threshold range, Gaussian width and box size.

The algorithm behind the program and other documentation can be found [here](http://sparx-em.org/sparxwiki/e2boxer).

## References
1. Hohn M et al. (2007). SPARX, a new environment for Cryo-EM image processing. JSB, 157(1): 47 – 55.
2. Tang et al. (2007). EMAN2: an extensible image processing suite for electron microscopy. JSB, 157 (1): 38 - 46.