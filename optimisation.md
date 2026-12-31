# PS3 Optimisation

I've learned a lot in a short time working on the PS3, and many of my discoveries are reusable and important for high performance PS3 development. 

I've written this document by hand, so I hope you find it human readable. If not, feel free to pass it to an LLM of choice to cross-check your code and see if it can be accelerated. Treat this as a performance discipline checklist.

## Rules

The following rules will help, particularly LLM-guided development, so read them carefully when looking for or implementing an optimisation. Read this first if nothing else.

1. Generalise solutions as much as possible across the game. If you find that one field in a game produces a redundant alpha copy, then make the whole game aware that redundant alpha copies may exist, and cut them automatically. This saves a lot of trial-and-error.
2. Scale graphics, not frame rate. This is good engineering discipline. Allow your effects to scale back gracefully as the frame budget gets close to its limit. Allowing anisotropic filtering, antialiasing and effects to scale in response to graphics load is an excellent, more invisible alternative to letting the game drop frames. Scale based on distance; there is no need to halve all instances of a flame effect, for instance, when reducing the furthest away is far less noticeable and saves the same headroom.
3. Use main XDR memory to help the RSX. Reading textures from XDR saves precious VRAM. In fzgx-ps3, textures in XDR performed just as well as VRAM in a test course (7.01ms vs 7.04ms).
4. Use the PPU as an orchestrator. The PPU can swizzle data before they reach the SPEs for better performance. Alleviate stalls with careful pipeline management and the use of both PPU threads.
5. **Never** emulate or inherit graphical assumptions from other consoles when native solutions exist. Good approximations are good optimisations. Ports from GameCube and Wii were using shaders to bit-exact replicate GameCube fog, when the RSX had a cheap fog unit that could perform the same calculation with minimal error and no discernible difference.
6. Judge by worst times, not averages. Averages can conceal the most noticeable performance pains. Don't aim for 60FPS average - aim for no scene to go above a frametime threshold, and for average workloads to lock several milliseconds below the ceiling. Headroom *must* be provisioned to avoid slowdown in real play.

The rest of this document follows with the details.

## SPEs

The SPEs are the most notorious part of the Cell itself, being 6 usable SIMD accelerators for the PPU and by extension the RSX. The PPU itself has obstacles to producing high performance CPU code, and the RSX will struggle to do everything on its own at higher resolutions, so clever use of the SPEs is essential.

The temptation is to dedicate one SPE to sound, another to visibility, another to graphics processing ... indeed, with their small 256KB space, this is sometimes all you can do. Particular sensitive tasks such as audio may benefit from a dedicated SPE. However, do not assume that just because an SPE has a task, it is at capacity! You will often find they have far more room than a single task. I made a mistake early in F-Zero GX, allocating one SPE to try to cut unseen vertices before they reach the RSX, without measuring how free the SPEs actually were. This operation was actually so simple I could stick it on the same SPE as audio and it was free, leaving the original SPE open to do anything else.

Better yet, use queues if your workload is complex. libspumars will help for this. ps3dev's recent [nucleus engine](https://github.com/ps3dev/nucleus-ps3) has a good working sample of SPE jobs on a queue synchronised with the GPU.

## RSX

The RSX has an Achilles' heel, but it is quite a capable GPU for its time. That big flaw is bandwidth. The RSX's bandwidth is slashed compared to the G70 it's based on, and so at high resolutions you need to be especially mindful of what that means for your performance.

It is possible to get great visuals at 1080p and 60FPS on PS3, but it requires good engineering discipline and a holistic understanding of the hardware. Your ultimate goal for 1080p is minimise the amount of times each pixel is shaded and blended, then make each shader cheaper.

- Use librsx for the best performance. Similar to Vulkan, librsx is a tight low-level API that gives you direct control over the RSX's buffers, state and synchronisation.
- Find the cost before you assume anything! Time each type of work separately and judge by worst times, not averages.
- At 1080p, pixels are usually the limit.
    - Count transparent layers in full screens, because effects can cover the screen several times over.
    - Turn off blending when alpha is always 1.
    - Don't expect alpha test to make a draw cheap! In fzgx-ps3, discarding faint edges of foliage saved nothing, but removing that foliage saved 2.6ms.
    - Use the SPEs to reject work before the RSX sees it. They can cull off-screen and back-facing parts and trim empty areas in transparent quads.
    - Merge passes. Every effect pass hits the RSX where it hurts most!
- Keep fragment programs short. 
    - Use the fixed hardware! It's there, and don't forget about it. Moving fog from the shader to the fog unit saved about 0.6 ms per picture and looked the same.
    - Move suitable calculations to the vertex program.
    - Use fewer registers and half precision where it looks the same.
- Make a point of managing memory early. Reserve large render targets at startup, avoid full screen copies, and you can use main memory for textures to save VRAM.
- Antialiasing doesn't need to be on the RSX. The SPEs can perform a perfectly good implementation of MLAA, 
- Scale quality with load. This is a lot nicer and more invisible than letting framerate drop. Make anti-aliasing adaptive and reduce effects gradually at distance to free up RSX time at a per-frame budget threshold before it hits its ceiling.
- Be strict - your code should aim to rest comfortably several milliseconds below your frame budget. Imposing this rule early will pay dividends. Use the various RSX tricks detailed here so far to ensure it has room to pull back under pressure.

An additional note, for graphics in particular: RPCS3 is useful for iteration, but it does not replicate every behaviour and consistently under-reports frame costs.

## PPU

The PPU is the heart of the Cell - a 3.2GHz, 1-core 2-thread PPC64 core. It is best seen as an orchestrator and primary core, while the SPEs perform acceleration on key tasks. A simple example is that one PPU thread may perform game logic, another for drawing, and then the SPEs can handle finer details like audio and video decoding, asset processing/conversion and software effects.

A few particular problems I want you to avoid:

* In. Order. Execution. Seriously, in-order execution means you must be so careful of your pipeline. Scrutinise your codebase's data layouts, scheduling and cache locality very closely.
    * Use both threads to minimise the damage caused by a stall. If thread 0 stalls, thread 1 can keep moving.
    * Investigate your cache. Misses to L2 are catastrophic owing to the PPU's deep, in-order pipeline and in times of PPU slowdown, must be immediately checked.
* Use AltiVec. The Cell has it - use it! The PPU will get bogged down by scalar maths. The Cell has 32 dedicated VMX registers to process four floats at once to bypass this entirely.
    * AltiVec shares the same quadword design as the SPEs, so you can swizzle data into SPE-friendly layouts locally before it reaches the SPEs.

## Conclusions

The PS3 is a powerful machine. It's versatile and capable at HD resolutions, with a unique and enjoyable architecture in the right hands. Its drawbacks must be carefully planned around, but a bit of love and polish can bring stellar results out of the hardware.

Enjoy the experience; you are writing code for the machine of the future!