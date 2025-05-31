DH2323 Project - Antialiasing
================

## Welcome to our DH2323 Project!

In this project we will experiment with different antialiasing methods and add them onto the second lab in our course.


## History

Finalize the project
-----

Added TAA to the Lab (Temporal Anti-aliasing)
-----



Added SSAA to the Lab (Supersample Anti-aliasing)
-----
Firstly we had to figure out how we were going to add SSAA to the already made lab code. Based on our research we made, the method primarily checks a sample size of pixels and averages out the color between them.
By playing around ourselves with the code, we made a anti-aliasing method that could be classified as SSAA.

As we made it ourselves it is not completly optimized, but with some help from ChatGPT, we could find a few improvement areas. Most likely if you would expand on this function, you would apply parallelization by using multi-threading but as we don't want to dive too deep into this we left it as is!
```c++
void DrawSSAA()
{
	const int N_SAMPLES = 4; // 2x2 supersampling
	float sample_offsets[4][2] = {
		{-0.25f, -0.25f},
		{ 0.25f, -0.25f},
		{-0.25f,  0.25f},
		{ 0.25f,  0.25f}
	};

	sdlAux->clearPixels();

	for (int y = 0; y < SCREEN_HEIGHT; ++y)
	{
		for (int x = 0; x < SCREEN_WIDTH; ++x)
		{
			vec3 pixelColor(0.0f);
			// Loopign over each subpixel sample
			for (int i = 0; i < N_SAMPLES; ++i)
			{
				float dx = sample_offsets[i][0];
				float dy = sample_offsets[i][1];

				vec3 d(x + dx - SCREEN_WIDTH * 0.5f, y + dy - SCREEN_HEIGHT * 0.5f, focalLength);
				d = R * d;

				Intersection closestIntersection;
				bool intersection = ClosestIntersection(cameraPos, d, triangles, closestIntersection);

				if (intersection)
				{
					vec3 directLight = DirectLight(closestIntersection);
					vec3 color = triangles[closestIntersection.triangleIndex].color * (directLight + indirectLight);
					pixelColor += color;
				}
			}
			// averaging to compute final color
			pixelColor /= float(N_SAMPLES);
			sdlAux->putPixel(x, y, pixelColor);
		}
	}
	sdlAux->render();
}
```
