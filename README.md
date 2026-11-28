# CUDA Mandelbrot Renderer

A CUDA program that computes a grayscale Mandelbrot image and writes a binary PGM image under the filename `mandelbrot.ppm`.

## Build and run

Use an NVIDIA GPU with a compatible driver and a CUDA Toolkit installation that supplies `nvcc`.

```sh
demo_dir="$(mktemp -d)"
make -B TARGET="$demo_dir/mandelbrot"
(cd "$demo_dir" && ./mandelbrot)
```

The commands compile [mandelbrot.cu](mandelbrot.cu) and write `mandelbrot.ppm` inside the temporary directory.
