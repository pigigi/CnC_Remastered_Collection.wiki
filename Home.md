# Notes on the CnC Remastered codebase

The main entry point is DLLInterface. That's what drives the main loop, input, update and rendering. It doesn't do much itself but that's where it all begins. CNC_Advance_Instance() is the real update function. Main_Loop() in CONQUER.CPP is dead code.

## Debugging

Computer_Message() - draws a random computer chatter message to the top of virtual screen, but will never go away because the legacy multiplayer messages list isn't updated with Manage(). To do so, restore the commented block in CNC_Advance_Instance().

::Messages.Add_Message() - is the next step that allows providing string, font and style. However he text will never go away unless Messages.Manage() isn't restored as explained above.

VisiblePage.Print() - draws text to specified virtual pixel position for the rest of the frame, before the page gets blitted, resulting in a very brief flash. Pixel position can be obtained with Map.Coord_To_Pixel(). Will use last used font. To change the latter, you can use Set_Font() but providing the actual font data is troublesome. To avoid that, use...

Simple_Text_Print() - prints text with font and style is passed in last parameter. Prints to LogicPage, which is the graphic buffer currently set up as the "work" buffer by the DLLInterface loop, which means that Simple_Text_Print() will give results only if called from Draw_It() or other rendering function. This is why, for quick-n-dirty screen output, calling Print() on the VisiblePage is the super-hacky way to go.

CCMessageBox() - seems OOO.


## Drawing

GraphicViewPortClass is the base class for graphic buffers and contains a variety of useful drawing functions for pixels, lines rectangles text and textures. There are a few of these buffer instances to consider:

    - 

Map.Coord_To_Pixel() -- main way of converting a game coordinate to a pixel position, printing or drawing to screen for instance.

Techno.Lines contains a list of data structures that will automatically get drawn as lines to screen. This is how the laser obelisks begin rendering their pew pew.

