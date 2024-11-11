# Visualizing data


(**Draft**)

# Visualizations

For publications, figures (and also tables) form the very first
impression to the reader. High quality visualizations are therefore
paramount to interest the reader and convey a strong message. In the
sections below we provide some starting points when it comes to
visualizing data in three dimensions. Pyvista is library designed for
fast 3D visualizations and interactive scenes, in a similar vein to vedo
and Open3d. While very fast to work with ease of use, the quality of the
images is sometimes a tradeoff.

The Mitsuba rendering engine on the other hand is differential rendering
library with python bindings. Materials, lighting, subsurface scattering
are all modeled, yielding photorealistic images and 3D figures. The cost
coming with a rendering engine is the complexity and the need to have a
full and deep understanding of materials, how light behaves and what
makes a scene good.

In my personal arsenal, both have their place and when used correctly
can yield stunning visualizations.

## Pyvista

The fastest for proto-typing and animations is pyvista. It runs in a
jupyter notebook and it is very fast to get results. Two unit qubes are
displayed side by side, but any set of point cloud can be rendered. The
line `pv.set_jupyter_backend("static")` displays the result as a static
image, whereas the option `trame` yields a pseudo-rendered scene at some
computational cost. If the backend is set to `html` a very fast
approximation is shown.

``` python
import numpy as np 
import pyvista as pv
pv.set_jupyter_backend("static")

# Generate random data
first_point_cloud = np.random.uniform(size=(1000,3))
second_point_cloud = np.random.uniform(size=(1000,3))

# Initialize the plotter with two subplots side by side.
# Window size controls the resolution.
pl = pv.Plotter(shape=(1, 2), border=False,window_size=[1600, 800])
pl.subplot(0, 0)
actor = pl.add_points(
    first_point_cloud,
    style="points",
    emissive=False,
    show_scalar_bar=False,
    render_points_as_spheres=True,
    color="lightblue",
    point_size=30,
    ambient=0.2,
    diffuse=0.8,
    specular=0.6,
    specular_power=20,
    smooth_shading=True,
)
pl.subplot(0, 1)
actor = pl.add_points(
    second_point_cloud,
    style="points",
    emissive=False,
    show_scalar_bar=False,
    render_points_as_spheres=True,
    scalars=second_point_cloud[:, 0],
    point_size=20,
    ambient=0.2,
    diffuse=0.8,
    specular=0.8,
    specular_power=40,
    smooth_shading=True,
)

pl.background_color = "w"
pl.link_views()
pl.camera_position = "yz"
pos = pl.camera.position
pl.camera.position = (pos[0], pos[1], pos[2] + 3)
pl.camera.azimuth = -45
pl.camera.elevation = 10
# create a top down light
light = pv.Light(
    position=(0, 0, 3), positional=True, cone_angle=50, exponent=20, intensity=0.2
)
pl.add_light(light)
pl.camera.zoom(1)
pl.show()
```

![](visualizations_files/figure-commonmark/cell-2-output-1.png)

For near realtime rendering the quality is great and by setting the
resolution higher and subsquently downscaling the image, a quality
sufficient for publication can be reached.

In the next example we will render a triangulation mesh with random node
coordinates. First we initialize the data we aim to render.

``` python
vertices = np.array([
       [ 0.2770244 , -0.40829167, -0.1979677 ],
       [ 0.2279335 ,  0.66183615,  0.00437725],
       [-0.36964747, -0.5378392 ,  0.00540141],
       [ 0.3479208 ,  0.06662527, -0.1221391 ],
       [-0.09430658,  0.10844991,  0.33278906],
       [-0.38892466,  0.10921948, -0.02246087]], dtype=np.float32)

faces = np.array([
        [0, 0, 0, 0, 1, 1, 2, 3],
        [1, 1, 2, 3, 2, 3, 4, 4],
        [2, 3, 4, 4, 5, 5, 5, 5]])

# Covert the faces to pyvista format mesh. 
# [num_vertices, v1, v2, ..., num_vertices, v1,v2,...] 
faces_flat = np.hstack(np.vstack([3*np.ones(faces.shape[-1],dtype=int),faces]).T.tolist())
```

Next we create the mesh and plot it with some opacity.

``` python
pl = pv.Plotter(lighting='none',
                     border=True,
                     line_smoothing=True, 
                     off_screen=True, 
                     window_size=[2000,2000])
light = pv.Light(light_type='headlight')
pl.add_light(light)

# Create the mesh object
mesh = pv.PolyData(vertices, faces_flat)
pl.add_mesh(
    mesh,
    color="lightgray",
    lighting=True,
    show_edges=True,
    line_width=5,
    preference='cell',
    opacity=.8,
    # smooth_shading=True,
)
pl.background_color = 'w'
pl.camera_position = 'xy'
pl.show()
```

![](visualizations_files/figure-commonmark/cell-4-output-1.png)
