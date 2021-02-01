# Notes on the CnC Remastered codebase

## How to read this pond of chunky half-digested brain vomit

### Disclaimer

I didn't work on C&C. Although I am a programmer of some experience, in this case I'm really just a hobbyist diving into the code base of one of the most memorable games of his childhood. Never even done much modding at all although I do know some stuff. Bit late to the party eh, but still. Just fucking around, y'know.

Now might be a good time to express a warning concerning my occasional dirty mouth. Dirty fingers. Hm. Nevermind, forget it. S'all good fun! Just take it east and leave your panties unknotted, but do keep them on, ffs.

Formatting will be a tad wonky so bear with me. It rubs me the wrong way too so there's a good chance I'll normalize it someday.


### Intention

Ok so, this isn't a tutorial, nor a technical reference. More a of a journal, really. Just a collection of personal notes and arbitrary discoveries I made as I rummaged more-or-less randomly around the code base while investigating how to get something done. This wasn't especially written with noobs in mind, although I may try to throw my personal tips and views and thoughts in from time to time, whether you want em or not. I suppose there's something to learn if you're into that sorta stuff.

The sections are neither comprehensive nor complete. Just some labels to help bundle somewhat related notes together. Some tidbits may belong in several sections. I won't update the whole thing every time I add sections or notes so some notes may seem misplaced. I don't really care. From time to time I might go over some parts and reogranise a bit, so don't panic eh?

Westwood were terrible half-baked programmers. Well, y'know, it was a different time, back when floats, divisions and function calls were pure decadence and documentation cost CPU cycles. I'm no hacker but shit, code readability mostly costs fuck all, starting with proper naming of variables and functions. C&C is an appalling mess of the worst programming practices, and frankly Petroglyph doesn't seem to have made much progress since the wild-west that were the 90s. So to cut it short(er), don't take the code you see in there as a good basis for learning how to program games, VCRs toasters or anything than can or can not be programmed for that matter. Your teammates will hate you - IF you ever get hired. So will I, and so will your friends, your family and your pets of all sexual identities and you will die alone and miserable like I will. You're better than that.

Hell yea I digress.

### Technical conventions

Lots of shtuff is global and doesn't use namespaces. For convenience I will use FILE.CPP::Function_Name() to indicate where global symbols I refer to are located, even though, again, they aren't in a namespace per se.

All classes are appended with *Class, which of course is blatantly retarded a style. I will often omit that, to save time and ink, but especially neurons.


## Architecture

The main entry point is DLLInterface. That's what drives the main loop: input, update and rendering and all that. It doesn't do much itself but that's where it all begins. CNC_Advance_Instance() is the real update function. It is based on CONQUER.CPP::Main_Loop(), which appears to be dead code.


## Debugging

Computer_Message() - prints a random AI chatter message to the top of the virtual screen. You have to set the camera against the top-left corner of the tactical view to see it as the text is *drawn on and over the actual map*. It will never go away as-is because the legacy multiplayer messages list Messages isn't updated by calling its Manage(). To do so, restore the commented block in CNC_Advance_Instance().

::Messages.Add_Message() - is a step down to a lower level that allows providing string, font and style. *Messages* is the same MessageListClass (MSGLIST.H) that Computer_Message() writes into. The printed text also won't go away unless Messages.Manage() is restored as explained above.

VisiblePage.Print() - draws text to specified virtual pixel position for the rest of the frame, before the page gets blitted, resulting in a very brief flash. Pixel position can be obtained with Map.Coord_To_Pixel(). Will use last used font. To change the latter, you can use Set_Font() but providing the actual font data is troublesome. To avoid that, use...

Simple_Text_Print() - prints text with font and style passed in last parameter. Prints to LogicPage, which is the graphic buffer currently set up as the "work" buffer by the DLLInterface loop, which probably explains why Simple_Text_Print() would give results only if called from Draw_It() or other rendering function. This is why, for quick-n-dirty screen output from any function, calling Print() on the VisiblePage is the super-hacky way to go.

CCMessageBox() - seems OOO.


## Drawing

### Class "architecture"

GraphicViewPortClass is the base class for graphic buffers and contains a variety of useful drawing functions for pixels, lines rectangles text and textures. GraphicBuffer class derives from BufferClass, and also from GraphicViewport, which is described as "an actual instance of an allocated buffer". Uhhhhhhhhokwhatever.

GraphicBuffer's purpose seemingly is to implement the DirectDraw interface (so to speak) - BUT! Its parent class GraphicViewport also has a DD_Linear_Blit_To_Linear() function, which is a huge abstraction fail, especially considering its IsDirectDraw BOOL! Oh. Magah. This right here is sloppy design college students would feel shame for.

The relationship between all these lovely classes is dubious and any attempt at visualizing it mentally is a surefire shortcut to dementia. Maybe GraphicBufferClass was created to add DirectDraw support in later versions of C&C. This could be inferred from looking at the history on github but I can't be assed.

So, we have GraphicViewPortClass that derives from both GraphicBuffer and Buffer, although GraphicBuffer is NOT a Buffer - very intuitive, brilliant job, guys. (Multipe inheritance wasn't as shunned back then and was common practice in C++ - and still is; multiple inheritance is very dangerous to sanity and extremely easy to abuse, as it is here, leading to atrocious bugs and hair loss - more examples to come; always prefer or at least consider composition for good, manageable and sensible code structure; lecture over) Then GraphicBuffer-not-a-buffer-Class takes a pointer to BufferClass in its ctor, and also in its two Attach() methods. Declared next to each other, one of these returns VOID and the other void - ffs - one's buffer parameter is called *graphic_buff* and the other *video_buff* - why? Is there a functional difference here? NAMING MATTERS, PPL. Anyhoo. It's all a huge fucking mess. So there's a weird family thing going on here, but I also can't be assed to figure it out.


### On to the useful stuff

There are many of these buffer instances to consider and manipulate.

  - LogicPage, defined in DRAWBUFF.H, seems to store a pointer to the current work buffer. The swap is made in CNC_Advance_Instance().
  - SeenBuf and HidPage, double-defined in GLOBALS.CPP and in EXTERNS.H. I reckon that in the end they refer to the same data. **stratospheric shrug**
  - VisiblePage, HiddenPage, also double-defined as above. VisiblePage is attached to SeenBuff, HiddenPage to HidPage (*slow clap*) in STARTUP.CPP:DLL_Startup().
  - VisiblePage: the buffer currently displayed on screen. Legacy code seems to only ever Clear() it, after playing movies, fading to black, drawing widescreen sidebars and whatnot. Note that sometimes it will then draw to *LogicPage*. Still, drawing to VisiblePage will have immediate effect and overwrite anything already rendered, until it is blitted away when rendering next frame begins. This works from anywhere/time in the code and hence is very useful for quick, temporary debug feedback. I didn't Un/Lock() it and it worked fine. Don't you ever dare to commit this sort of usage though.
  - HiddenPage: the inactive page from a previous frame's render? Clear()ed a lot. No effect if drawn/printed to.
  - SeenBuff: OMFG. This is weird and hilarious and full of cringe. SeenBuff is an instance of GraphicsViewportClass that is initialized to VisiblePage in GLOBALS.CPP. I don't know why, but so far so good. The fun part is that GraphicsViewportClass::ctor() takes a pointer to a GraphicsBufferClass - WHICH IS A CHILD CLASS OF THE ONE WANTING A POINTER TO IT. Don't do this, kids. Like any self-respecting swinger, parents shouldn't be aware of their children. This creates a horrible cyclic dependency that, although easily solved with a forward declaration, makes absolutely no sense.

Use GraphicBufferClass::Lock() and Unlock() when drawing for speed and presumably to block the (MT'd?) rendering process until you're done. I

Map.Coord_To_Pixel() -- main way of converting a game coordinate to a pixel position, printing or drawing to screen for instance.

Techno.Lines contains a list of data structures that will automatically get drawn as lines to screen. This is how the laser obelisks begin rendering their pew pew.

