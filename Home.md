# Notes on the CnC Remastered codebase

## How to read this pond of chunky half-digested brain vomit

This isn't a tutorial. This is just a collection of personal notes and arbitrary discoveries I made as I rummaged more-or-less randomly around the code base while investigating how to get something done. This wasn't especially written with noobs in mind, although I may try to throw personal tips and thoughts in from time to time. I suppose you can stil learn quite a bit if you're into that sorta stuff.

The sections are neither comprehensive nor complete. Just some labels to help bundle somewhat related notes together. Some tidbits may belong in several sections. I won't update the whole thing every time I add sections or notes so some notes may seem misplaced. I don't really care. From time to time I might go over some parts and reogranise a bit, so don't panic eh?

Westwood were terrible half-baked programmers. There. C&C is an appalling mess of the worst programming practices, and frankly Petroglyph doesn't seem to have made much progress since the wild-west that were the 90s. Don't take the code you see as a good basis for learning how to program games, VCRs toasters or anything than can or can not be programmed for that matter. Your teammates will hate you if you ever get hired. So will your friends, your family and your pets of all sexual orientations and you will die alone and miserable like I will. And me as well.

Most, well, *everything* is global and doesn't use namespaces. For convenience I will use FILE.CPP::Function_Name() to indicate where global symbols I refer to are located, even though, again, they aren't in a namespace per se.

I can have a bit of a dirty mouth at times. Dirty fingers. Er, forget it. Anyway you've been warned.

Aight enough of this shit.

## Architecture

The main entry point is DLLInterface. That's what drives the main loop, input, update and rendering. It doesn't do much itself but that's where it all begins. CNC_Advance_Instance() is the real update function. Main_Loop() in CONQUER.CPP is dead code.

## Debugging

Computer_Message() - draws a random computer chatter message to the top of virtual screen, but will never go away because the legacy multiplayer messages list isn't updated with Manage(). To do so, restore the commented block in CNC_Advance_Instance().

::Messages.Add_Message() - is the next step that allows providing string, font and style. However he text will never go away unless Messages.Manage() isn't restored as explained above.

VisiblePage.Print() - draws text to specified virtual pixel position for the rest of the frame, before the page gets blitted, resulting in a very brief flash. Pixel position can be obtained with Map.Coord_To_Pixel(). Will use last used font. To change the latter, you can use Set_Font() but providing the actual font data is troublesome. To avoid that, use...

Simple_Text_Print() - prints text with font and style passed in last parameter. Prints to LogicPage, which is the graphic buffer currently set up as the "work" buffer by the DLLInterface loop, which means that Simple_Text_Print() will give results only if called from Draw_It() or other rendering function. This is why, for quick-n-dirty screen output, calling Print() on the VisiblePage is the super-hacky way to go.

CCMessageBox() - seems OOO.


## Drawing

GraphicViewPortClass is the base class for graphic buffers and contains a variety of useful drawing functions for pixels, lines rectangles text and textures. There are many of these buffer instances to consider. Of special interest are

    - LogicPage, defined in DRAWBUFF.H and seems to store apointer to the current work buffer. The swap is made in CNC_Advance_Instance().
    - VisiblePage, HiddenPage, defined in GLOBALS.CPP but also identically as extern in EXTERNS.H. I reckon that in the end they refer to the same data. 
    - VisiblePage: the buffer currently displayed on screen. Legacy code seems to only ever Clear() it, after playing movies, fading to black and whatnot. Note that sometimes it will then draw to *LogicPage*. Still, drawing to VisiblePage will have immediate effect and overwrite anything already rendered, until it is blitted away when rendering next frame begins. This works from anywhere/time in the code and hence is very useful for quick, temporary debug feedback. I didn't Un/Lock() it and it worked fine. Don't you ever dare to commit this sort of usage though.
    - HiddenPage
    - SeenBuff: OMFG. This is weird and hilarious and full of cringe. SeenBuff is an instance of GraphicsViewportClass that is initialized to VisiblePage in GLOBALS.CPP. I don't know why, but so far so good. The fun part is that GraphicsViewportClass::ctor() takes a pointer to a GraphicsBufferClass - WHICH IS A CHILD CLASS OF THE ONE WANTING A POINTER TO IT. Don't do this, kids. Like any self-respecting swinger, parents shouldn't be aware of their children. This creates a horrible cyclic dependency that, although easily solved with a forward declaration, makes absolutely no sense.

Use GraphicBufferClass::Lock() and Unlock() when drawing for speed and presumably to block the (MT'd?) rendering process until you're done. I

Map.Coord_To_Pixel() -- main way of converting a game coordinate to a pixel position, printing or drawing to screen for instance.

Techno.Lines contains a list of data structures that will automatically get drawn as lines to screen. This is how the laser obelisks begin rendering their pew pew.

