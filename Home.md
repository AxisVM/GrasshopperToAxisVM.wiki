![alt text](https://github.com/AxisVM/GrasshopperToAxisVM/blob/master/Documentation/images/AxisVM%20logo.bmp)
# Grasshopper to AxisVM with *AxisVM Export*

The *AxisVM Export* Grasshopper plugin enables creating structural models and exports them to [AxisVM](https://axisvm.eu/index.html) structural analysis and design software. 

The *AxisVM Export* plugin communicates with AxisVM through its [COM interface](http://axisvm.eu/axisvm_products_programming.html). The export requires that AxisVM and Rhinoceros+Grasshopper programs are all installed on the same computer. After starting the export, AxisVM will automatically launch, showing the exported model.

## Prerequisites
* [AxisVM X4](https://axisvm.eu/index.html)
* [Rhinoceros version 6](https://www.rhino3d.com/download)
* Grasshopper 1.0.0005 (included in Rhinoceros 6)

## Installation
Install Rhinoceros 6 and AxisVM X4. AxisVM COM server has to be registered within the operating system. Registration makes AxisVM COM objects available for other programs. COM server is registered after installation of AxisVM. Older versions of AxisVM must be unregistered first. See details in the [AxisVM COM Server Reference Guide](http://ftp2.myaxisvm.com/downloads.axisvm/com/axisvm_com%209.3.pdf).

Download the *GHtoAxisVM.gha* file from the [latest release](http://www.food4rhino.com/app/axisvm-export). Drag-and-drop this file into the Grasshopper canvas. Alternatively, place the gha file in the Grasshopper components folder. You can find this folder through the Grasshopper menu by clicking on File, Special Folders, Components Folder.

Restart Rhino and open Grasshopper. There should be a new tab in Grasshopper named AxisVM.

In case you don't see the tab, go to Grasshopper components folder, right click on *GHtoAxisVM.gha*, select properties and click on Unblock.

Download the [example files](http://www.food4rhino.com/app/axisvm-export).

## Export options
Currently, models with straight lines can be exported from Grasshopper. There are two available exporting options:
* lines;
* line elements, for which the element type (truss, beam, rib), material property, and cross-section have to be defined.

## Defining a line element
The group name, element type (truss, beam, rib), material property, and cross-section should all be defined as strings. The group name helps to distinguish elements in Grasshopper. Any group name can be given (e.g. beams, columns) and this will not influence the AxisVM model. The material property and the cross-section have to be chosen from the AxisVM type libraries (see restrictions below). It is essential that the exact names are given in the strings.

![alt text](https://github.com/AxisVM/GrasshopperToAxisVM/blob/master/Documentation/images/create%20and%20export%20line%20member.jpeg)

Currently, the following types can be used from the AxisvM libraries:
* material property: according to the Eurocodes (from AxisVM material library);
* cross-section: I, hollow (pipe, box), solid round and rectangular cross-sections (from AxisVM cross-section library).

## Units
All the models are exported in meters, regardless of the Rhino settings.

## Examples and templates
The Overview.gh demonstrates the use of all the components. It shows how to create and export a simple beam and a more complex parametric 3D gridshell structure.

One of the main advantages of linking AxisVM with Grasshopper is that in Grasshopper, it is possible to create parametric models (templates) easily. For example, the geometry of a truss can be defined by its span, height, and structural layout parameters. Example GH template files are FrameTemplate.gh and TrussTemplate.gh. 

![alt text](https://github.com/AxisVM/GrasshopperToAxisVM/blob/master/Documentation/images/export%20gridshell%20to%20AxisVM.png)