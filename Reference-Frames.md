<img src="uploads/soldier_ref_frame_image_topological.png" width=600px>

j

<img src="uploads/soldier_ref_frame_images_side.png" width=600px>

j

<img src="uploads/soldier_ref_frame_images_superimposed.png" width=600px>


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

```math
\theta_x = \mathbb{pitch}
\theta_y = \mathbb{roll}
```

## Equations of motion in terms of state matrix variables

```math
x_{k, world} = x_{k - 1, world} + v_{x, k - 1, world} \sigma\\
y_{k, world} = y_{k - 1, world} + v_{y, k - 1, world} \sigma\\
\theta_{(x, y, z), k} = \theta_{(x, y, z), k - 1} \omega_{(x, y, z), k - 1} \sigma\\
\omega_{(x, y, z), k} = \omega_{(x, y, z), k - 1}
```

### State matrix, F

(without rotational acceleration)

```math
F = 
\begin{bmatrix}
1 & 0 & \sigma & 0 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 1 & 0 & \sigma & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 0 & 1 & 0 & 0 & \sigma & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & \sigma & 0\\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & \sigma\\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0\\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1
\end{bmatrix}
```

### Measurement vector, z

<!-- ```math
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
``` -->

(without acceleration)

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
\end{bmatrix}
```

## Equations of motion of measured variables in terms of state variables

<!-- ```math
x_{k, world} = x_{k - 1, world} + (v_{x, chassis} \cdot \cos{\theta_z} - v_{y, chassis} \sin{\theta_z}) \cdot \delta + \frac{1}{2} (v_{x, chassis} \cdot \cos{\theta_z} + v_{y, chassis} \cdot \sin{\theta_z}) \cdot \delta^2\\\\
y_{k, world} = y_{k - 1, world} + (v_{x, chassis} \cdot \sin{\theta_z} - v_{y, chassis} \cos{\theta_z}) \cdot \delta + \frac{1}{2} (v_{x, chassis} \cdot \sin{\theta_z} + v_{y, chassis} \cdot \cos{\theta_z}) \cdot \delta^2
``` -->


To convert a velocity vector from world relative to chassis relative, perform the following
rotation matrix:

```math
\begin{bmatrix}
v_{x, chassis}\\
v_{y, chassis}
\end{bmatrix} =
\begin{bmatrix}
\cos{\theta_z} & -\sin{\theta_z}\\
\sin{\theta_z} &  \cos{\theta_z}
\end{bmatrix}
\begin{bmatrix}
v_{x, world}\\
v_{y, world}\\
\end{bmatrix} =
\begin{bmatrix}
v_{x, world} \cos{\theta_z} - v_{y, world} \sin{\theta_z}\\
v_{x, world} \sin{\theta_z} + v_{y, world} \cos{\theta_z}
\end{bmatrix}
```

For 3D, a 3D rotation matrix may be used to obtain a satisfactory result.

### Measurement equation, h

```math
h(x) =
\begin{bmatrix}
v_{x, world} \cos{\theta_{z}} - v_{y, world} \sin{\theta_{z}}\\
v_{x, world} \sin{\theta_{z}} + v_{y, world} \cos{\theta_{z}}\\
\theta_{x, IMU} + \omega_{x, IMU} \delta\\
\theta_{y, IMU} + \omega_{y, IMU} \delta\\
\theta_{z, IMU} + \omega_{z, IMU} \delta\\
\omega_{x, IMU}\\
\omega_{y, IMU}\\
\omega_{z, IMU}\\
\omega_{z, IMU}\\
\end{bmatrix}
```
