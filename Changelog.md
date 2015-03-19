# Changelog #

### Version 1.9.0.32 ###

  * support for 4d cubes
  * no longer using casacore for coordinates, instead using ASTlib
  * better unit autoscaling in profiles

### Version 1.9.0.28 ###

  * addel labels to histogram (issue 61)
  * last layout is now re-applied on browser resize (issue 58)
  * added manual edit of histogram clip values (issue 47)
  * movie player - added a more visible toggle to view more options (issue 29)
  * side-bar adapting based on image type loaded (issue 22)

### Version 1.9.0.27 ###

  * added color to sliders in colormap dialog
  * added gamma correction to colormap dialog (issue 59)

### Version 1.9.0.26 ###

  * fixed QU profile window spontaneously resizing itself when too small (issue 57)
  * fixed Z profiles unzooming when hovering over main view (issue 56)


### Version 1.9.0.25 ###

  * gaussian 2d fit - the fit ellipse(s) now correctly disappear when the fitting tool window is closed (issue 32)
  * performance improvements to interactive zoom (issue 49)
  * fixed zoom issue in QU profile (issue 54)
  * region stats profiles now behave like the rest of z-profiles: right click to move to frame, cursor synchronization, x-range zoom synchronization (issue 52, issue 53)
  * re-positioned g1d user interface to the right, combined it with plot settings, thus eliminating some wasted space
  * fixed bug where g1d fitter would recalculate when resizing the window while manual initial conditions were activated (issue 55)
  * merged fitting results/intial guess table into one (at the bottom of the window)