<img src="uploads/soldier_ref_frame_image_topological.png" width=600px>

j

<img src="uploads/soldier_ref_frame_images_side.png" width=600px>

j

<img src="uploads/soldier_ref_frame_images_superimposed.png" width=600px>


## Equations of motion

```math
x_{k, world} = x_{k - 1, world} + (v_{x, chassis} \cdot \cos{\theta_z} - v_{y, chassis} \sin{\theta_z}) \cdot \delta + \frac{1}{2} (v_{x, chassis} \cdot \cos{\theta_z} - v_{y, chassis} \cdot \sin{\theta_z}) \cdot \delta^2\\\\
y_{k, world} = y_{k - 1, world} + (v_{x, chassis} \cdot \sin{\theta_z} - v_{y, chassis} \cos{\theta_z}) \cdot \delta + \frac{1}{2} (v_{x, chassis} \cdot \sin{\theta_z} + v_{y, chassis} \cdot \cos{\theta_z}) \cdot \delta^2
```

## Kalman filter related matrices and equations

### State vector, x

All rotation is implicitly measured relative to the static world reference frame.

```math
x = 
\begin{bmatrix}
x_{world}\\
y_{world}\\
v_{x, world}\\
v_{y, world}\\
\theta_x\\
\theta_y\\
\theta_z\\
\omega_x\\
\omega_y\\
\omega_z\\
\alpha_x\\
\alpha_y\\
\alpha_z
\end{bmatrix}
```

Should the state vector include rotational acceleration?

```math
x = 
\begin{bmatrix}
x_{world}\\
y_{world}\\
v_{x, world}\\
v_{y, world}\\
\theta_x\\
\theta_y\\
\theta_z\\
\omega_x\\
\omega_y\\
\omega_z
\end{bmatrix}
```

### State equation, f

(without rotational acceleration)

```math
f(x) = 
\begin{bmatrix}
1 & 0 & \sigma & 0 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 1 & 0 & \sigma & 0 & 0 & 0 & 0 & 0 & 0\\
...
\end{bmatrix}
### Measurement vector, z

```math
z = 
\begin{bmatrix}
v_{x, chassis}\\
v_{y, chassis}\\
\theta_{x, IMU}\\
\theta_{y, IMU}\\
\theta_{z, IMU}\\
\omega_{x, IMU}\\
\omega_{y, IMU}\\
\omega_{z, wheels}\\
\omega_{z, IMU}\\
\alpha_{x, IMU}\\
\alpha_{y, IMU}\\
\alpha_{z, IMU}
\end{bmatrix}
```

### Measurement equation, h