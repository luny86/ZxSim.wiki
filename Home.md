# ZxSim
## An experiment in developing a platform independent layer that allows easy porting of old retro-games.
Over the years I have broken down old ZX Spectrum games and tried porting remakes onto the PC. Over the years the main issue I tend to hit is using third party libraries for the graphics and sound. These tend to either change a lot over the years or become obsolete, so my 'very long term' projects stop working an require a lot of work just to get them on the ground again. So I came up with the idea of concentrating on a middle layer simplifying the use of third party layers. With this in mind there are now much better platforms such as Unity and Godot, improving over the open source libraries that use surfaces and abstract graphic layers. I'm hoping something like this will speed up any development or experimentation required to understand the games.

This project is a mix of:
1. A showcase for my C# and software engineering skills.
2. Allow quick development when needing to get data from the original game to the PC.
3. An experimentation in the development of a clean abstraction layer.

## Pyjamarama
As I already have a port of Pyjamarama in C#, I though this would be a good place to start. The game already had a simple abstract layer between the game and the MS .NET graphics and windows. This was a good example of breaking due to the change from Mono to DotNet, which now doesn't include any graphics or windows layer when using Linux. This is combined with an interest in how Godot works, having not used Godot until this project.

![First attempt at a room deocding](https://www.luny.co.uk/images/zxsim_pyj001.png)

This uses a snapshot of the original binary and converts the bytes into bitmaps and data used by the C#. The aim is to eventually transfer these to more modern formats (PNG, JSON) and have classes that replace the decoding ones for the more modern formats. With this in mind every project and object needs to take this plug-in mentality and allow an easy to swap out abstraction.

![The start of a working game](https://www.luny.co.uk/images/zxsim_pyj002.png)

As the game grows the idea is to expand the output and use more of the modern abilities changing something that is a direct simulation to a modern port with improve visuals and gameplay.

![The start of a working game](https://www.luny.co.uk/images/zxsim_pyj003.png)