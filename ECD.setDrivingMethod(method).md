## Description:
Function that sets the variable that stores the method in which the display is going to be driven. Could be 'P' for paralled driving method (the segments are all updated at once) or 'S' for sequential driving method (the segments that need to be oxidated will be done first and after the segments that need to be reduced). When using 'P' the limitation is that the supply voltage has to be the sum of the oxidation voltage and the reduction voltage.
## Parameter:
method: char.

'P' for paralel driving and 'S' for sequential driving.

'P' is set by default.
## Returns:
None