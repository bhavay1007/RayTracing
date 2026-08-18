# Physically Based C++ Ray Tracer

A high-performance, physically based 3D rendering engine built in Modern C++. This engine simulates the physics of light transport (path tracing) to produce photo-realistic images featuring global illumination, soft shadows, material reflections/refractions, and depth of field.

---

## 🚀 Key Features

* **Physically Based Shading (BRDFs):**
  * **Lambertian (Diffuse):** Simulates rough, matte surfaces using random unit vector scattering.
  * **Metal (Specular):** Simulates polished, reflective surfaces with customizable surface roughness (fuzziness parameter).
  * **Dielectric (Glass/Water):** Simulates refractive transparent surfaces using Snell's Law and Schlick's approximation for fresnel reflection.
  * **Diffuse Light:** Area light sources (emissive materials) that cast physically-accurate soft shadows.
* **Camera Optics:**
  * Fully positionable camera with adjustable target (`lookfrom` and `lookat`).
  * Field of View (FOV) control.
  * **Defocus Blur (Depth of Field):** Simulates physical camera lenses using stochastic sampling inside a defocus disk.
* **Anti-Aliasing:** Implements jittered sub-pixel multi-sampling to remove jagged edges and produce smooth transitions.
* **Stochastic Path Tracing:** Utilizes Monte Carlo integration to compute diffuse bounces, global illumination, and realistic shadows.

---

## 🛠️ Architecture & Math Under the Hood

The engine is built on strong object-oriented principles and vector mathematics:
* **Object Polymorphism:** Features a base `hittable` class to allow arbitrary geometric shapes (e.g., spheres) to integrate seamlessly into a single scene structure (`hittable_list`).
* **Vector Operations:** Leverages a custom 3D vector math utility (`vec3`) optimized for dot products, cross products, reflections, and refractions.
* **Optics & Physics:**
  * **Refraction:** Computed using Snell's Law: 
    $$\eta \cdot \sin(\theta) = \eta' \cdot \sin(\theta')$$
  * **Fresnel Reflectance:** Schlick's approximation determines the ratio of light reflected vs. refracted based on the viewing angle:
    $$R(\theta) = R_0 + (1 - R_0)(1 - \cos\theta)^5$$

---

## 📁 Repository Structure

* `src/`
  * `camera/` — Handles ray generation, camera settings, and main render loop (`camera.h`).
  * `hittable_objects/` — Defines shapes (`sphere.h`) and scene grouping structures (`hittable.h`, `hittable_list.h`).
  * `material/` — Implements surface scattering physics (`material.h`).
  * `utility/` — Vector math, interval utilities, and helper functions (`vec3.h`, `color.h`, `rtweekend.h`).
* `images/` — Sample rendered `.ppm` outputs from the engine.
* `CMakeLists.txt` — Build system configuration.

---

## 💻 Getting Started

### Prerequisites
* A C++ compiler supporting C++17 or later (GCC, Clang, or MSVC)
* [CMake](https://cmake.org/) (Version 3.10+)

### Building the Project
Clone the repository and run the build:

```bash
git clone https://github.com/bhavay1007/RayTracing.git
cd RayTracing
mkdir build && cd build
cmake ..
cmake --build .
```

### Running the Renderer
Run the executable to generate a render. The engine outputs raw PPM image data to the console, which can be redirected to a file:

```bash
# On macOS/Linux:
./RayTracing > output.ppm

# On Windows (PowerShell):
./RayTracing.exe > output.ppm
```

*Note: You can open `.ppm` files using free image tools like GIMP, Photoshop, or online converters.*

---

## 📈 Future Enhancements
* **Multithreading:** Parallelize the render loop (using standard threads or OpenMP) to speed up rendering.
* **Bounding Volume Hierarchy (BVH):** Accelerate ray-object intersections for complex scenes.
* **OBJ Mesh Loading:** Load and render complex 3D models using triangle intersection algorithms.
