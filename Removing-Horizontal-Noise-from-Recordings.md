Version 4 Miniscopes with version numbers under v4.40 (these include v4.34 and v4.30) may show some small horizontal row noise in their neural imaging recordings. If this is the case, we have outlined 2 solutions below for removing this noise. One is a post-processing spatial filter approach using a Python Jupyter Notebook and the other is a hardware modification. We generally recommend using the offline post-processing approach as it seems to work very well and doesn't require any tricking modification to your hardware.

This noise shows up due to less than adequate noise rejection of one of the on-board voltage regulaters on the V4 Rigid-Flex PCB. The electrowetting lens driver ends up injecting noise at around 5KHz back into the 3.3V voltage regulator which then directly affects the reference voltage pin of the CMOS image sensor. This causes some pixel rows in the recorded data to be slightly dimmer or brighter than they should be. 

Miniscopes with version v4.40 and later will include the denoising hardware modification natively on the Rigid-Flex PCB so no additional denoising solution should be needed.

== Denoising Jupyter Notebook

https://github.com/Aharoni-Lab/Miniscope-v4/tree/master/Miniscope-v4-Denoising-Notebook

<p align="center">
  <img width="600" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Denoise/Denoising Notebook Example.PNG">
</p>

<br clear=all>

== Hardware Hot Fix 

<p align="center">
  <img width="600" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Denoise/VDD_PIX_Hot_Fix_PCB.png">
</p>

<br clear=all>