Parallax is one of the most confusing aspects of Skyrim modding. This page serves as a guide to explain everything as concisely as possible.

# Introduction

The naming of various shaders and parallax types is possibly the worst development in Skyrim modding ever, it causes confusion among even experienced users. First of all, everyone is after Parallax, but Parallax is only one rendering technique. Modern modding is capable of many other things which this guide will go over.

# Bethesda's Vanilla Parallax

Skyrim has a built-in parallax shader with no mods, but it doesn't work. [SSE Parallax Shader Fix](https://www.nexusmods.com/skyrimspecialedition/mods/31963) and early versions of [ENBSeries](http://enbdev.com/download_mod_tesskyrimse.html) fixed this shader and allowed parallax mods to start being developed in Skyrim. This is a rudimentary implementation: parallax effect only with no shadows.

# Complex Parallax

Later, [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) and current versions of [ENBSeries](http://enbdev.com/download_mod_tesskyrimse.html) implemented what is known as "complex parallax". Complex parallax is an enhanced version of vanilla parallax which adds shadows around the parallax bumps that react to lighting. **"Parallax" mods will by default be rendered with the complex parallax technique. Therefore, differentiating between "Complex Parallax" and "Parallax" mods on nexus is not required, they are interchangeable as there is nothing the mod author needs to change for their mod to be "complex parallax", it just happens automatically if you have the requirements.**

# Complex Material

Complex parallax is still limited.