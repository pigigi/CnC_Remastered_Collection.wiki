# Notes on the CnC Remastered codebase

## How to read this pond of chunky half-digested brain vomit

### Disclaimer

I didn't work on C&C. Although I am a programmer of some experience, in this case I'm really just a hobbyist diving into the code base of one of the most memorable games of his childhood. Never even done much modding at all although I do know some stuff. Bit late to the party eh, but still. Just fucking around, y'know.

Now might be a good time to express a warning concerning my occasional dirty mouth. Dirty fingers. Hm. Nevermind, forget it. S'all good fun! Just take it east and leave your panties unknotted, but do keep them on, ffs.

Formatting will be a tad wonky so bear with me. It rubs me the wrong way too so there's a good chance I'll normalize it someday.


### Intention

Ok so, this isn't a tutorial, nor a technical reference. More a of a journal, really. I come here to write to my teddy bear, dear you, when I can't wrap my head around the spaghetti. So the result is just a collection of personal notes and arbitrary discoveries I made as I rummaged more-or-less randomly around the code base while investigating how to get something done. This wasn't especially written with noobs in mind, although I may try to throw my personal tips and views and thoughts in from time to time, whether you want em or not. I suppose there's something to learn if you're into that sorta stuff.

The sections are neither comprehensive nor complete. Just some labels to help bundle somewhat related notes together. Some tidbits may belong in several sections. I won't update the whole thing every time I add sections or notes so some notes may seem misplaced. I don't really care. From time to time I might go over some parts and reogranise a bit, so don't panic eh?

Westwood were terrible half-baked programmers. Well, y'know, it was a different time, back when floats, divisions and function calls were pure decadence and documentation cost CPU cycles. I'm no hacker but shit, code readability mostly costs fuck all, starting with proper naming of variables and functions. C&C is an appalling mess of the worst programming practices, and frankly Petroglyph doesn't seem to have made much progress since the wild-west that were the 90s. So to cut it short(er), don't take the code you see in there as a good basis for learning how to program games, VCRs toasters or anything than can or can not be programmed for that matter. Your teammates will hate you - IF you ever get hired. So will I, and so will your friends, your family and your pets of all sexual identities and you will die alone and miserable like I will. You're better than that.

So yeah, this is also a big stinkin giant rant. Let's rant together. You know you want it. Let's rant together.

Do I digress? Hell yea I digress.


### Style

Lots of shtuff is global and doesn't use namespaces. For convenience I will use FILE.CPP::Function_Name() to indicate where global symbols I refer to are located, even though, again, they aren't in a namespace per se.

All classes are appended with *Class, which of course is blatantly retarded a style. I will often omit that, to save time and ink, but especially neurons.

Slashes within symbols (variables or functions) denote a variation on said symbol. Seen/HidBuff refers to SeenBuff and/or HidBuff, Bit_It_In/Scale() refers to Bit_It_In() and/or Bit_It_In_Scale(). Exact meaning varies. Use your head and you'll do fine, I promise.

Sometimes sentences that shouldn't be questions will stil end with a question mark. This is a quick hack to signify that I'm not all that certain - okay, even *less* certain, of what was just asserted.


## Architecture

The whole engine abuses and misuses inheritance to combine smaller features into fully functional types. Ok, I'll admit, they boys are unto something here, there was a noble intention, learned in kindergarten but still. Anyway, the result is this: everything is everything. For example, because every combative object derives from TarCom to inherit its battle features, every infantry IS a turret. Bra-fucking-vo. That makes all the sense in the fucking universe. In addition, nothing can ever change at runtime, with the static, unwieldy monolithism being remedied to by setting flags that must be checked every frame, for every object, to enable and disable each and every possible behavior. Le. Fucking. Ugh! Huge, huge waste, in both memory and processing time, let alone brain matter, for the reader and everyone else involved. So very terrible.

The main entry point is DLLInterface. That's what drives the main loop: input, update and rendering and all that. It doesn't do much itself but that's where it all begins. CNC_Advance_Instance() is the real update function. It is based on CONQUER.CPP::Main_Loop(), which appears to be dead code.

CONQUER.H/CPP used to be the heart of the game but now has many dead functions.

DEFINES.H is full of juicy goodness.

TYPE.H contains the declaration and definition of monst/all? interactive objects in the game, sometimes called actors nowadays. I will try to refrain from using the common RTS term *unit* when referring to the latter because UnitClass is the type representing vehicles. Let's use uh, let's say, the base class for that, Object, even though it seems very abstract to me because of my personal, contemporary experience with it, but whatever.

A team in the game is represented by HouseClass. These include singleplayer GDI and NOD, ambivalent multiplayer entries, civilians and more.

TechnoClass is the basis for buildings, infantry, units and aircraft (and more?), in other words everything a house owns and commands - and conquers. *snort*

BDATA.CPP, IDATA.CPP, UDATA, ADATA.CPP, etc. contain the *TypeClass "template" objects for all units - DAMMIT - in the game, ie the read-only shared data defining their behavior and performance. There is one instance for every specific ~~unit~~ object "type".

TarComClass, short for targeting computer *fart*, is the base class for combat-enabled ojects. It derives from TurretClass. 

## Style

Again, a lot if not most is global. Global functions, global variables. Not always easy to keep track of things or relationships or guess what something does, given that everything has access to everything. Don't do gobals, kids. Use namespaces.

Most classes end in -Class, about which I already babbled my derision. The file declaring said class will often be the class-less class name, .H, all caps. Don't forget to check out the Win32Lib folder, which contains platform-specific gfx and audio implementations but also GUI.

Function names are written as Function_Name(), variables like var_iables, although the names of the latter are rarely descriptive and underscores scarce in their case.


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

Damn. Ok so **the gist is**:

VisiblePage is attached to SeenBuff, HiddenPage to HidPage, whatever that means. SeenBuff and HidPage are the ones to manipulate. Set_Logic_Page() sets the buffer that many functions will manipulate but usually shouldn't be messed about with. If you use such a function, just use the LogicPage it's been set up with?

CONQUER.CPP:Blit_Hid_Page_To_Seen_Buff() exists.

There are several LogicPage == &SeenBuff checks when dealing with the mouse.


### Buffers and blitting

The various Blit methods called on a GraphicViewPortClass object copy part or the entirety of it to a destination buffer. There's a bunch more though, like GraphicViewPortClass::Scale(), which calls a public Linear_Scale_To_Linear(). Oh and don't forget To_Buffer, also on GraphicViewportClass, because we definitely needed more confusion. 

There's also Buffer_To_Page(), so I'm not quite sure what's what and when to use which, I ever start messing with that stuff. Even better, Buffer_To_Page() is defined in both GBUFFER.H and DrawMisc.cpp, which mostly contains assembler implementations, while the former calls Buffer_To_Page() in DrawMisc, framing the call between GraphicViewPortClass::Un/Lock(), and the only difference in signature being the pointerification of the last parameter. Holy fucking hell. Eff that effin ess. I reckon that most code actually calls the GBUFFER version with a reference, which gets sent to MiscDraw. It is used extensively by GUI to draw themselves on top.


### The screen

Map : GScreenClass : VectorClass<CellClass>


### On to the useful stuff

There are many of these buffer instances to consider and manipulate.

  - LogicPage, defined in DRAWBUFF.H, seems to store a pointer to the current work buffer. The swap is made in CNC_Advance_Instance().
  - SeenBuf and HidPage, double-defined in GLOBALS.CPP and in EXTERNS.H. I reckon that in the end they refer to the same data. *stratospheric shrug*
  - VisiblePage, HiddenPage, also double-defined as above. VisiblePage is attached to SeenBuff, HiddenPage to HidPage (*slow clap*) in STARTUP.CPP:DLL_Startup().
  - VisiblePage: the buffer currently displayed on screen. Legacy code seems to only ever Clear() it, after playing movies, fading to black, drawing widescreen sidebars and whatnot. Note that sometimes it will then draw to *LogicPage*. Still, drawing to VisiblePage will have immediate effect and overwrite anything already rendered, until it is blitted away when rendering next frame begins. This works from anywhere/time in the code and hence is very useful for quick, temporary debug feedback. I didn't Un/Lock() it and it worked fine. Don't you ever dare to commit this sort of usage though.
  - HiddenPage: the inactive page from a previous frame's render? Clear()ed a lot. No effect if drawn/printed to.
  - SeenBuff: OMFG. This is weird and hilarious and full of cringe. SeenBuff is an instance of GraphicsViewportClass that is initialized to VisiblePage in GLOBALS.CPP. I don't know why, but so far so good. The fun part is that GraphicsViewportClass::ctor() takes a pointer to a GraphicsBufferClass - WHICH IS A CHILD CLASS OF THE ONE WANTING A POINTER TO IT. Don't do this, kids. Like any self-respecting swinger, parents shouldn't be aware of their children. This creates a horrible cyclic dependency that, although easily solved with a forward declaration, makes absolutely no sense.

Use GraphicBufferClass::Lock() and Unlock() when drawing for speed and presumably to block the (MT'd?) rendering process until you're done. I

Map.Coord_To_Pixel() -- main way of converting a game coordinate to a pixel position, printing or drawing to screen for instance.

Techno.Lines contains a list of data structures that will automatically get drawn as lines to screen. This is how the laser obelisks begin rendering their pew pew.


# Unsorted stuffsies

### CellClass::Occuppy_Up/Down()
Seems to be be the way objects are logically added and removed from cells. Read as "Occuppy" and "Unocuppy" maybe.

### MAPSEL.CPP:Bit_It_In/Scale()
Probably a typo, this 
