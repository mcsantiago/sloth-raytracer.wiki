# Challenge
While implementing a raytracer for a computer graphics project, I encountered a perplexing issue: my normalize() function, which was designed to adjust the direction of a vector, was unexpectedly modifying the color properties of the sphere objects. The raytracer's colors were significantly distorted, which traced back to a function that calculated the closest intersecting sphere given a ray. This function needed to return both the intersected sphere and the distance of intersection, or indicate no intersected sphere when there was no intersection.

The function was implemented to return a pair comprising of a pointer to a Sphere and a float representing the distance. The pointer was aimed at a locally defined Sphere object. The issue arose due to the returned pointer pointing to a local object that had already gone out of scope.

# Approach
I methodically debugged the issue by isolating sections of the code. By selectively commenting out parts of the code, I was able to identify the normalize() method as the source of the color distortion.

# Solution
The crux of the issue lay not with the normalize() method, but rather with the scope and lifetime of the Sphere object that the pointer was referencing. The ClosestIntersection function was returning a pointer to a Sphere object that was local to the function, and thus, was destroyed once the function completed its execution. This led to the pointer becoming a dangling pointer, causing unexpected behavior and distortion in the sphere colors.

I resolved this issue by adjusting the ClosestIntersection function to return the index of the closest sphere instead of a pointer. Using this index, I was able to reference the sphere directly from the scene array, which was within the scope and maintained the integrity of the Sphere objects and their properties. This adjustment successfully eliminated the color distortion and restored the correct rendering of the sphere colors in the raytracer.

This experience underlined the importance of understanding and managing the scope and lifecycle of objects in C++, especially when dealing with pointers and object references.