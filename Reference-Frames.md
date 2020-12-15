<img src="uploads/soldier_ref_frame_image_topological.png" width=600px>

j

<img src="uploads/soldier_ref_frame_images_side.png" width=600px>

j

<img src="uploads/soldier_ref_frame_images_superimposed.png" width=600px>


## Equations of motion

```math
x_{k, world} = x_{k - 1, world} + v_{x, chassis} \cdot cos \theta * \delta + \frac{1}{2} \cdot v_{x, chassis} \cdot \cos{\theta_z} \cdot \delta^2\\
y_{k, world} = y_{k - 1, world} + v_{y, chassis} \cdot cos \theta * \delta + \frac{1}{2} \cdot v_{y, chassis} \cdot \sin{\theta_z} \cdot \delta^2\\
```

```math
x = 
\begin{bmatrix}
x\\
y\\
v_x\\
v_y\\
\theta_x\\
\theta_y\\
\theta_z\\
\omega_x\\
\omega_y\\
\omega_z\\
\alpha_x\\
\alpha_y\\
\alpha_z\\
\end{bmatrix}
```
