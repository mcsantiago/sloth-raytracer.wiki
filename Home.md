# Project Overview

This ray tracer is really just for educational purposes as I go through the basics of Physically Based Rendering (PBR) from the ground up. Currently, this ray tracer just does a basic trace calculation through a scene of spheres and calculates a basic color combination based on the object's reflectivity property. Far from the cutting edge, I know, but it's a start! I am planning on seeing how far I can take it just by using Apple's M1 chip, then start porting to Metal as I go to GPU land. 

# Design and Architecture

Currently all of the main operations live in the main.cpp file. I plan on refactoring this as I go along and abstracting this out into an actual engine object of sorts. I use a lot of vector mathematics, all of the operations live in the `geometry.h` file. I am also brushing the dust off of my C++, so currently this is targeting C++11, but I plan on steering towards a C++17 target in the future since it appears a lot of modern C++ applications use this. 

# References

- [Computer Graphics from Scratch](https://gabrielgambetta.com/computer-graphics-from-scratch/)
- [Ray Tracing in One Weekend Series](https://raytracing.github.io/)