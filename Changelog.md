# Changelog #

### Version 1.9.0.32 ###

  * support for 4d cubes
  * no longer using casacore for coordinates, instead using ASTlib
  * better unit autoscaling in profiles

### Version 1.9.0.28 ###

  * addel labels to histogram ([issue 62](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=62))
  * last layout is now re-applied on browser resize ([issue 59](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=59))
  * added manual edit of histogram clip values ([issue 48](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=48))
  * movie player - added a more visible toggle to view more options ([issue 30](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=30))
  * side-bar adapting based on image type loaded ([issue 23](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=23))

### Version 1.9.0.27 ###

  * added color to sliders in colormap dialog
  * added gamma correction to colormap dialog ([issue 60](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=60))

### Version 1.9.0.26 ###

  * fixed QU profile window spontaneously resizing itself when too small ([issue 58](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=58))
  * fixed Z profiles unzooming when hovering over main view ([issue 57](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=57))


### Version 1.9.0.25 ###

  * gaussian 2d fit - the fit ellipse(s) now correctly disappear when the fitting tool window is closed ([issue 33](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=33))
  * performance improvements to interactive zoom ([issue 50](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=50))
  * fixed zoom issue in QU profile ([issue 55](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=55))
  * region stats profiles now behave like the rest of z-profiles: right click to move to frame, cursor synchronization, x-range zoom synchronization ([issue 53](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=53), [issue 54](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=54))
  * re-positioned g1d user interface to the right, combined it with plot settings, thus eliminating some wasted space
  * fixed bug where g1d fitter would recalculate when resizing the window while manual initial conditions were activated ([issue 56](https://code.google.com/p/cyberska-image-viewer/issues/detail?id=56))
  * merged fitting results/intial guess table into one (at the bottom of the window)