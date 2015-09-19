
A robust **Image Properties** editor is available if you select the ![](http://i.imgur.com/6b5g7x3.png) icon in the D2D toolbar (as of CAVE build 14.4.1-6n3), and this dialog is also available in the on-right-click-hold menu as **Imaging**.  Here you have controls for **Brightness**, **Contrast**, and **Alpha** (transparency), and controls to change or edit the colormap and interpolation properties.

![](http://i.imgur.com/UtvoQ6G.png)

- **Edit Resource (Edit GFS-40km ...)** -  A button at the top of the dialog will open an editor for the selected color maps where you can adjust in RGB or HSB.
- **Interpolate Image** - relevant for image resources like Radar and Satellite (grids are already interpolated before being converted to an image).  The image below shows the Unidata 1km DHR composite display as a raw raster (left), and with interpolation enabled. 

![](http://i.imgur.com/eaonCx3.png)

## Load Grid Contours as an Image

The default behavior for loading a grid is a wire frame contour.  Some of the bundles in the **Models** menu include grid parameters which are loaded as images, from definitions in the *volumebrowser* localization directory XML files.

![](http://i.imgur.com/jGc6HDc.png)

At bottom-right in the **Resource Stack** you can hold the right mouse button (again, **hold**, not click) to load a menu of options.  Different options appear depending on the resource type selected.  

![](http://i.imgur.com/VYKn0Ir.png)

For a wire frame grid resource you have the option to **Load as Image**.

You will see the image resource loaded at the **bottom** off the stack, acting as a background image in the display to not obscure other resources. 

![](http://i.imgur.com/1XooZHF.png)

Hold right-click again on the image in the resource stack, and you can select **Change Colormap**

![](http://i.imgur.com/oHYGFLa.png)

which will load a dialog to select from all colormap files (*.cmap) available to D2D.  Grid, MRMS, NPP, Radar, Satellite, and manu custom color maps.

![](http://i.imgur.com/jksKHmO.png)