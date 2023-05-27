# Adding SDL

In the latest update, I integrated SDL into the project for creating a window, handling basic user input, and presenting the ray-traced image in real-time. This was a major enhancement to the user experience, as it allowed for immediate feedback during the ray tracing process.

One interesting challenge I faced during this integration was dealing with different data types between my ray tracer's image data and SDL's texture data. The ray tracer originally stored image data as an array of `unsigned char` values, representing Red, Green, Blue, and Alpha (RGBA) channels for each pixel. However, SDL's `SDL_UpdateTexture` function expects an array of `uint32_t` values, with each value encoding an RGBA pixel.

To bridge this gap, I navigated through the type conversion process, merging the four `unsigned char` values of each pixel into a single `uint32_t` value. It was a simple, yet crucial step that allowed the ray-traced image to come alive on screen through SDL's functions.

Because I plan on displaying the images to SDL in real time, I decided to refactor the Image class's data buffer from `unsigned char` (or byte) to `uint32_t`. Then when I needed to, I could just convert the buffer back into `unsigned char` to print to PNG.

The real change happened in the Image class's `setPixel` and `writeToDiskAsPNG` functions to account for this refactor:
```C++
void Image::setPixel(int x, int y, Color color) {
    if (x <= -1*width / 2 || x >= width / 2 || y <= -1*height / 2 || y >= height / 2) {
        return;
    }
    int cx = x - (width / 2);
    int cy = (height / 2) - y;
    int index = (cy * width + cx); 
    // No longer had to account for each byte.. rather now I use some bit manipulation to pack the bytes into the uint32
    data[index] = 0 + (color.r << 24) + (color.g << 16) + (color.b << 8) + (color.a);
}
```

```C++
void Image::writeToDiskAsPNG(const std::string &filename)  {
    // Luckily we only have to do this when we write to PNG, and even then the new buffer gets discarded
    int size = width * height * static_cast<int>(channels);
    unsigned char converted_data[size];
    for (int index = 0; index < width * height; index++) {
        int data_idx = index*4;
        converted_data[data_idx + 0] = (data[index] >> 24) & 255;
        converted_data[data_idx + 1] = (data[index] >> 16) & 255;
        converted_data[data_idx + 2] = (data[index] >> 8) & 255;
        converted_data[data_idx + 3] = data[index] & 255;
    }
    stbi_write_png(filename.c_str(), width, height, channels, converted_data, width * channels);
}
```

While it might seem like a minor detail, this experience subtly highlights the potential for data compatibility challenges that can surface when weaving different libraries or APIs into a single project. Resolving these types of issues, no matter how straightforward they may seem, often contributes to the intricate art that is programming.
