The V4 Miniscope consists of a Rigid-Flex PCB, filter set, achromatic lens set, half-ball lens, electrowetting lens, and machined or printed body. Below outlines the details of each of these components. For details on options of how to purchase/produce these components, go to the [[Part Procurement]] page of this wiki.

TODO: Show exploded image of Miniscope.

## Machined or Printer Parts
The design files for the Miniscope housing and base plate can be found in the "Miniscope-v4-Body-Parts" folder of this repository. The files are saved as both Fusion 360 design files and as STL files. We generally suggest you have the 3 body parts of the Miniscope machined out of Delrin (see [[Part Procurement]] for more details) but we have also had a lot of success 3D printing them using the Formlabs Form3 printer and their black resin. We suggest the base plate be machined out of Aluminum but this can also be made out of plastic or 3D printed on a Form3 printer but will be slightly less supportive. These components have been designed to be modular, allowing researchers to swap them in and out depending on the features needed. Below is a description of these parts:

### Objective Module

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Objective_Module_V4_2.PNG">

The Objective Module fits two 3mm diameter achromatic lenses along with an electrowetting lens. Combined, the optics of the Objective Module act similar to a table-top objective. If you are familiar with the V3 Miniscope, this lens stack replaces the 2mm diameter Objective GRIN lens previously used and has the added benefits of less chromatic aberration, larger FOV, longer working distance, and electronic focusing.

<br clear=all>

### Excitation Module

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Excitation_Module_V4_2.PNG">

The Excitation Module holds the mount for the excitation LED, excitation filter, and attaches to the side of the Emission Module. It also acts as a cover plate for the dichroic in the Emission Module.

<br clear=all>

### Emission Module

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Emission_Module_V4_2.PNG">

The Emission Module acts as the central body of the V4 Miniscope. It holds a dichroic, half-ball lens, and achromatic tube lens. 

<br clear=all>

### V4 Base Plate

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Baseplate_V4_2.PNG">

The base plate provides a rigid mount on the animal's skull for the Miniscope to attach to. It uses a 00-80 set screw to fix the Miniscope in place while imaging. It is important that the fit between the base plate and Miniscope is a slip fit with minimal gap. When the Miniscope is locked in place, the corner opposite the set screw should not make contact with the base plate. Instead the 2 side walls on either side of the corner make contact between the Miniscope and base plate and provide stable support.

<br clear=all>

## Rigid-Flex PCB

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Rigid_Flex_PCB.PNG">

The Rigid-Flex PCB holds all the on-board electronics needed for the V4 Miniscope. It contains a U.FL coax connector, voltage regulators, serializer, CMOS imaging sensor, BNO055 head orientation sensor, microcontroller, excitation LED and driver, and electrowetting lens driver. If you need to do any soldering rework on this board, it should be baked at 120 degrees C for at least 2 hours before hand.
 
The KiCad, BOM, gerbers, and Pick and Place files are provided in this repository. More details can be found on the [[Rigid Flex PCB]] page.

<br clear=all>

## Optical Filters

The majority of the documentation for the V4 Minsicope is centered around imaging neural activity using GCaMP. That being said, by swapping out the LED and filter set, the Miniscope is capable of imaging most fluorophores. Most filter manufacturers can dice any of their filters to custom sizes, just remember the standard V4 Miniscope design was designed to work with 1mm thick filters. Thinner or thicker filters might require additional modification.

### Excitation Filter

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Filter_4mmx4mm_Excitation.PNG">

The excitation filter is a 4mm x 4mm x 1mm band-pass optical filter used to narrow the spectrum of the excitation LED. For exciting GCaMP's we suggest using:
* Vender: Chroma
* Part Number: ET470/40x
* Note: Diced to 4mm x 4mm in size

<br clear=all>

### Emission Filter

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Filter_4mmx4mm_Emission.PNG">

The emission filter is a 4mm x 4mm x 1mm long-pass or band-pass optical filter used to block out any remaining excitation light from the imaging sensor. For imaging GCaMP's fluorescence we suggest using:
* Vender: Chroma
* Part Number: ET525/50m
* Note: Diced to 4mm x 4mm in size

<br clear=all>

### Dichroic

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Filter_4mmx6mm_Dichroic.PNG">

The dichroic is a 6mm x 4mm x 1mm  filter used to reflect short, excitation wavelengths and pass longer, emission wavelengths. For imaging GCaMP's fluorescence we suggest using:
* Vender: Chroma
* Part Number: T495lpxr
* Note: Diced to 6mm x 4mm in size

<br clear=all>

## Lenses

The V4 Miniscope uses all off the shelf lenses. The design no longer relies on an objective GRIN lens which improves abberations, field-of-view, working distance, customization, and removes any issues with procuring GRIN lenses.

### Achromatic Lenses

<img align="right" width="150" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Lens_Ach_3mm.PNG">

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Lens_Ach_4mm.PNG">

Three achromatic lenses make up the majority of the optical imaging path. Two of these lenses are 3mm diameter lenses and sit in the Objective Module, the third is a 4mm lens in the Emission Module and acts as a focusing tube lens. By mix and matching the focal lengths of the two lenses in the Objective Module, a range of working distances and fields-of-view can be achieved. For more information on that visit the [[Lens Configurations]] page. Below outlines the standard configuration which achieves single cell resolution, ~1mm diameter FOV, and ~1mm working distance:

Quantity | Vendor | Part Number | Description
--- | --- | --- | --- 
2 | Edmund Optics | [45-089](https://www.edmundoptics.com/p/3mm-dia-x-6mm-fl-mgfsub2sub-coated-achromatic-doublet-lens/5580/) | 3mm diameter, 6mm FL achromat used in the objective module
1 | Edmund Optics | [63-691](https://www.edmundoptics.com/p/4mm-dia-x-10mm-fl-mgfsub2sub-coated-achromatic-doublet-lens/18408/)| 4mm diameter, 10mm FL achromat used in the emission module

<br clear=all>

### Electrowetting Lens

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/EWL_A25H.PNG">

<br clear=all>

### Half-ball Lens

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Half_Ball_Lens.PNG">

<br clear=all>

## Cabling and Connectors

### Coaxial Cable

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Coax_Cable.PNG">

<br clear=all>

### Coax to SMA Connector

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Coax2SMA_Connector.PNG">

<br clear=all>

### Hirose U.FL Connector

<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/blob/master/img/Componets/Hirose_U_FL_Connector.PNG">

<br clear=all>

## Other Items

Screws
Epoxy
Glue

## Additional Tools

Torx
UV curing gun?
Filter paper or Kim Wipes