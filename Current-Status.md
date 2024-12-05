## November 23 2024

In the previous post I stated that I was putting Gopher2600 into maintenance mode. Some things have changed since then . My original intention was to only fix bugs reported by anybody who uses the emulator. I have in fact made three releases since that time, containing bug fixes and some smaller features.

So while not "maintenance mode" exactly, I have been working less on the project. But recently I have been working on improving the CRT emulation. My goal for Gopher2600 is now to not only provide an accurate and robust Atari 2600 emulator but to also accurately emulate the television. After all, the television, particularly the CRT television, is an important part of the 2600 games system.

I have experimented with differing bezel options to complement the already existing CRT effects. And I have very recently begun working on authentic color generation. The early results of both are very promising.

![Screenshot from 2024-11-23 15-50-23](https://github.com/user-attachments/assets/962c11c5-1481-4c62-83ab-b7a62c60faf1)

Screen reflections, more visible with a darker picture, help sell the illusion of the CRT glass. The reflections look far better when you can see the emulator running.

![Screenshot from 2024-11-23 15-50-05](https://github.com/user-attachments/assets/58822713-4a1a-4cc2-ac29-df03d2782d8d)

The full computationally generated NTSC palette _(all generated colours in these screenshots are work-in-progress)_

![Screenshot from 2024-11-23 16-26-28](https://github.com/user-attachments/assets/beeb0253-7bb4-4e5f-b82b-58029f6adc15)

I've also solved a long-standing problem with regards to monitor VSYNC under X11. In fact, the whole rendering pipeline is much more robust. All in all, the future of the display for Gopher2600 is looking good. I'm now feeling much more confident in being able to produce a v1.0 of the emulator before long.

_Note that these changes are not yet pushed to the repository_

I'm also considering a project name change for v1.0 because I no longer feel that the name suits the project. Gopher2600 started out partly as an experiment with Go and so emphasising the roots seemed appropriate. However, I think that time has passed and so maybe another name should be adopted.

Moreover, somebody has since released a Nintendo64 emulator called [Gopher64](https://github.com/gopher64/gopher64)! Although, Gopher2600 predates Gopher64, I'm comfortable with the idea of changing the name to ensure the projects are viewed as distinct. Truth be told, I find it bizarre that there are now two separate emulators with similar names. But hey! It doesn't really matter I suppose. I might keep the name yet.

## July 19 2024

The current status of Gopher2600 is maintenance. I'm happy to fix specific bugs people may have but I won't be adding anything substantial. This may change in years to come but I have other projects that I want to focus on. Too many years have been wasted on this and I need to look at something else.

### **Self Reflection**

Gopher2600 started out as a way of exploring the Atari2600. I had written a small 4k game for console and enjoyed doing so. What I didn't enjoy was cycle-counting. So Gopher2600 was originally meant to be a cycle-counter. It slowly grew from that into a complete emulator. That wasn't my intention when I started but each step led me to the inevitable result.

During early development I tried my best to keep the project well engineered. I was learning Go at the same time (this is my first Go project) so some early development choices are now incorrect, and maybe even incorrect at the time. As such there are areas of the code that undoubtedly require refactoring. Moreover, I began to add features requested by users. This has meant that the emulator has gained a genuine utility but to do so I cut corners during development. Therefore, the way different parts of the project communicate with one another is not always uniform in the way you might expect. If I ever return to the project then a refactoring would be a good start.

From a Go perspective, I think the language is fine for this sort of development. I'm unsure whether the language has had an impact on the performance, which is slow when compared to Stella for example. Profiling suggests that my method of TIA emulation is the bottleneck. However, my method also means the emulation can be paused and inspected during a single CPU cycle. This was very useful during development of the emulator itself but whether it's useful to the general 2600 developer is debatable.

I'm particularly pleased that I've kept the bill of materials to a minimum. The very large requirements like SDL and OpenGL are only used by the GUI version of the emulator. Although I've not made any effort to package the components separately, it is possible to use the emulator core in other contexts. The https://github.com/JetSetIlly/Gopher2600-Utils/ repository contains a couple of (slightly out-of-date) examples including a sketch that uses the Ebiten system.

On a personal level this project was a departure from my normal way of working. I have never really released anything before this and certainly never accepted development input from anyone else. On the whole, interacting with other people has been a positive experience and meant that the project has grown far beyond the original scope. Although imperfect I am happy with the current state. It's not good enough for the v1.0 tag but it's good for me :-)
