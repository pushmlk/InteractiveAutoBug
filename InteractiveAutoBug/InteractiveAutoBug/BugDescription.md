#### InteractiveAuto does not use Interactive Server rendering: .Net 8.0, 9.0 and 10.0

**Describe the Bug:**</br>
This issue is similar to another github issue that was closed ([link](https://github.com/dotnet/aspnetcore/issues/54657))


This issue has two parts:<br>
1. When InteractiveAuto render mode is used with prerendering, the page first renders with Static Server rendering 
and then, as soon as the WASM is loaded, it switches to Interactive WebAssembly rendering. 
It does not switch to Interactive Server rendering while the WASM is loading. 
This results in a degraded user experience as, after the page loads, it is not interactive for a few seconds until the WASM is loaded.
I'm displaying @RendererInfo.Name on the page to determine which renderer is being used. 
2. When InteractiveAuto render mode is used without prerendering, the page doesn't load until the WASM is loaded takes a few seconds to loads with Interactive WebAssembly rendering. 
It does not switch to Interactive Server rendering while the WASM is loading. 
This results in a degraded user experience as, after the page loads, it is not interactive for a few seconds until the WASM is loaded.
I'm displaying @RendererInfo.Name on the page to determine which renderer is being used. 
3. If the same page is loaded on FireFox with WASM support turned off, the page loads with Static Server rendering and does not switch to Interactive Server rendering.

It looks like, in both cases, the page never switches to Interactive Server rendering.
I tested this with .NET 10.0 and Visual Studio Community 2022 (64-bit) - Preview (version 17.14.13) in debug mode;

**Expected Behavior:**</br>
The 

