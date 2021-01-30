The below image shows a topological image of the chassis and world reference frames. The world
reference frame has an origin defined by where the robot starts. The chassis reference frame for our
purposes is defined to have an origin in the middle point of the wheelbase. In the chassis frame,
"x" is forward, "y" is to the left of forward, and "z" is straight up (not shown in the image below).

Then define the amount the robot has moved in the world reference frame by comparing the difference
between the position of the chassis and world reference frames. In the diagram, for some direction
d, this is indicated as $`\Delta d_{world}`$, but in vectors and matrices below this will simply be
defined as $`d_{world}`$. The topological image also illustrates $`\theta_z`$, which is the yaw angle
offset of the chassis reference frame relative to the world reference frame. This is given by the
yaw angle calculated via IMU accelerometer and gyroscope readings.

<img src="uploads/soldier_ref_frame_image_topological.png" width=600px>

This image shows the chassis and world reference frames side by side in 3D. When the world relative
reference frame is initialized on startup, the position of the chassis and world frames are
identical. The image here shows the world reference frame is lower and to the left of the chassis,
indicating that since initialization, the chassis has moved to the right and up.

<img src="uploads/soldier_ref_frame_images_side.png" width=600px>

Superimposing the chassis and world frames in 3D allows us to focus on defining the other angles, 
$`\theta_x`$ and $`\theta_y`$. The image below shows that by finding the angle difference between
$`z_{world}`$ and $`z_{chassis}`$ and then decomposing the angle difference onto the world's x and y
axis, one can find the angles $`\theta_x`$ and $`\theta_y`$. Also note that some angle $`\theta_a`$ is
always normal to the axis $`a`$. The same is true for the x, y, and z components.

<img src="uploads/soldier_ref_frame_images_superimposed.png" width=600px>

All of the following kalman filter implementations define  an extended kalman filter that may
measure the state of motion of the chassis at some given time $`t`$. For all implementations, the
state vector is defined to be in the world relative frame. Many of the measurements are not done in
world relative frame, which is where using an extended kalman filter comes in to perform nonlinear
transformations from chassis to world relative coordinates.

## Kalman filter related matrices and equations, all states

In this implementation, all possible states are included, including acceleration and the z
direction. 

### State vector, x

```math
x =
\begin{bmatrix}
x_{world}\\
y_{world}\\
z_{world}\\
v_{x, world}\\
v_{y, world}\\
v_{z, world}\\
a_{x, world}\\
a_{y, world}\\
a_{z, world}\\
\theta_{x, world}\\
\theta_{y, world}\\
\theta_{z, world}\\
\omega_{x, world}\\
\omega_{y, world}\\
\omega_{z, world}\\
\alpha_{x, world}\\
\alpha_{y, world}\\
\alpha_{z, world}\\
\end{bmatrix}
```

#### Equations of motion in terms of state matrix variables

```math
x_{k, world} = x_{k - 1, world} + v_{x, k - 1, world} \sigma + a_{x, k - 1, world} \sigma^2\\
y_{k, world} = y_{k - 1, world} + v_{y, k - 1, world} \sigma + a_{y, k - 1, world} \sigma^2\\
z_{k, world} = z_{k - 1, world} + v_{z, k - 1, world} \sigma + a_{z, k - 1, world} \sigma^2\\
v_{x, k, world} = a_{x, k - 1, world} \sigma\\
v_{y, k, world} = a_{y, k - 1, world} \sigma\\
v_{z, k, world} = a_{z, k - 1, world} \sigma\\
a_{x, k, world} = a_{x, k - 1, world}\\
a_{y, k, world} = a_{y, k - 1, world}\\
a_{z, k, world} = a_{z, k - 1, world}\\
\theta_{(x, y, z), k} = \theta_{(x, y, z), k - 1} + \omega_{(x, y, z), k - 1} \sigma + \alpha_{(x, y, z), k - 1} \sigma^2 \\
\omega_{(x, y, z), k} = \omega_{(x, y, z), k - 1} + \alpha_{(x, y, z), k - 1} \sigma
\alpha_{(x, y, z), k} = \alpha_{(x, y, z), k - 1}
```

### State matrix, F

We use a state matrix here instead of a state equation because converting from $`x_{k - 1}`$ to
$`x_{k}`$ is linear.

```math
F = 
\begin{bmatrix}
1&0&0&\sigma&0&0&\frac{1}{2}\sigma^2&0&0&0&0&0&0&0&0&0&0&0\\
0&1&0&0&\sigma&0&0&\frac{1}{2}\sigma^2&0&0&0&0&0&0&0&0&0&0\\
0&0&1&0&0&\sigma&0&0&\frac{1}{2}\sigma^2&0&0&0&0&0&0&0&0&0\\
0&0&0&1&0&0&\sigma&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&1&0&0&\sigma&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&1&0&0&\sigma&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&1&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&1&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&1&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&1&0&0&\sigma&0&0&\frac{1}{2}\sigma^2&0&0\\
0&0&0&0&0&0&0&0&0&0&1&0&0&\sigma&0&0&\frac{1}{2}\sigma^2&0\\
0&0&0&0&0&0&0&0&0&0&0&1&0&0&\sigma&0&0&\frac{1}{2}\sigma^2\\
0&0&0&0&0&0&0&0&0&0&0&0&1&0&0&\sigma&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&1&0&0&\sigma&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&1&0&0&\sigma\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&1&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&1&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&1\\
\end{bmatrix}
```

### Measurement vector, z

```math
z = 
\begin{bmatrix}
v_{x, chassis}\\
v_{y, chassis}\\
\theta_{x, chassis}\\
\theta_{y, chassis}\\
\theta_{z, chassis}\\
\omega_{x, chassis}\\
\omega_{y, chassis}\\
\omega_{z, wheels}\\
\omega_{z, chassis}\\
\alpha_{x, chassis}\\
\alpha_{y, chassis}\\
\alpha_{z, chassis}
\end{bmatrix}
```

#### Equations of motion of measured variables in terms of state variables

A rotation matrix to convert world frame to body frame given chassis IMU data is used.

Let the matrix below be defined as $`R`$:

```math
R = 
\begin{bmatrix}
\cos{\theta_z}\cos{\theta_y} & \cos{\theta_z}\sin{\theta_x}-\sin{\theta_z}\cos{\theta_x} & \cos{\theta_z}\sin{\theta_y}\cos{\theta_x}-\sin{\theta_z}\sin{\theta_x}\\
\sin{\theta_z}\cos{\theta_y} & \sin{\theta_z}\sin{\theta_x}+\cos{\theta_z}\cos{\theta_x} & \sin{\theta_z}\sin{\theta_y}\cos{\theta_x}-\cos{\theta_z}\sin{\theta_x}\\
-\sin{\theta_y} & \cos{\theta_y}\sin{\theta_x} & \cos{\theta_y}\cos{\theta_x}\\
\end{bmatrix}_{world}
```

<!-- See Pose Estimation of a Mobile Robot Based on Fusion of IMU Data and Vision Data Using an Extended Kalman Filter, page 7 -->

So the following statements may be defined:

```math
\begin{bmatrix}
v_x\\
v_y\\
v_z
\end{bmatrix}_{chassis} =
R
\begin{bmatrix}
v_x\\
v_y\\
v_z
\end{bmatrix}_{world}
```

```math
\begin{bmatrix}
\theta_x\\
\theta_y\\
\theta_z
\end{bmatrix}_{chassis} =
R
\begin{bmatrix}
\theta_x\\
\theta_y\\
\theta_z
\end{bmatrix}_{world}
```

etc.

### Measurement equation, h

## Kalman filter related matrices and equations, no acceleration
#### Equations of motion in terms of state matrix variables
### State vector, x
### State matrix, F
### Measurement vector, z
#### Equations of motion of measured variables in terms of state variables
### Measurement equation, h

## Kalman filter related matrices and equations, no acceleration, no z direction

TODO most of the angle stuff is wrong -> While this is still true, most of the math stuff is wrong based on pedantics and angular motion. If we take everything into consideration, and be logical about things, the math should function properly.

The following equations define an extended kalman filter that may measure the state of
motion of the chassis at some given time $`t`$. Acceleration is not included in the state vector and
no z direction is measured as well for simplification. This means $`\theta_x`$ and $`\theta_y`$ are
also not included.

Some problems with this is that using t while keeping sigma is not appropriate. In most of these equations sigma is used instead of 't'. and while some physics texts use sigma for time, sigma is not always = time in terms of angular motion. Sometimes sigma, mathematically is 1/(sec*radians). Since radians are not really a real unit, it gets cancelled out. This is a problem if we dont use radians, but instead use degrees for theta and omega.

### State vector, x

```math
x = 
\begin{bmatrix}
x_{world}\\
y_{world}\\
v_{x, world}\\
v_{y, world}\\
\theta_{z, world}\\
\omega_{z, world}
\end{bmatrix}
```

#### Equations of motion in terms of state matrix variables
##### these have been changed to reflect better equations

```math
x_{k, world} = x_{k - 1, world} + v_{x, k - 1, world} \sigma\\
y_{k, world} = y_{k - 1, world} + v_{y, k - 1, world} \sigma\\
\theta_{(x, y, z), k} = \theta_{(x, y, z), k - 1} + \omega_{(x, y, z), k - 1} \sigma\\
\omega_{(x, y, z), k} = \omega_{(x, y, z), k - 1}
```

### State matrix, F

```math
F = 
\begin{bmatrix}
1 & 0 & \sigma & 0 & 0 & 0\\
0 & 1 & 0 & \sigma & 0 & 0\\
0 & 0 & 1 & 0 & 0 & 0\\
0 & 0 & 0 & 1 & 0 & 0\\
0 & 0 & 0 & 0 & 1 & \sigma\\
0 & 0 & 0 & 0 & 0 & 1\\
\end{bmatrix}
```
There is a huge problem with the state matrix. The problem lies in the 5th row. The math there does not make any sense in terms of a pure physics standpoint. 

Theta = theta * omega * sigma is the original equation. 
that would mean that the angle is the angle times angular velocity times time. That, logically gives angle^2. So the math is based on theta = theta + omega * sigma to give this.

F should still be 
```math
F = 
\begin{bmatrix}
1 & 0 & \sigma & 0 & 0 & 0\\
0 & 1 & 0 & \sigma & 0 & 0\\
0 & 0 & 1 & 0 & 0 & 0\\
0 & 0 & 0 & 1 & 0 & 0\\
0 & 0 & 0 & 0 & 1 & \sigma\\
0 & 0 & 0 & 0 & 0 & 1\\
\end{bmatrix}
```

but the reference equation needs to be changed. Its been updated.

### Measurement vector, z

```math
z = 
\begin{bmatrix}
v_{x, chassis}\\
v_{y, chassis}\\
\theta_{z, world}\\
\omega_{z, wheels}\\
\omega_{z, world, IMU}\\
\end{bmatrix}
```

Pedantic Question: If z is based on a top-down view, how can it be based on vx and vy? Shouldn't it also be based on v_z? If not v_z, should we not use omega_x and omega_y as well as their counterparts that dont take into account rate of change - theta_x and theta_y? 

Answer: The z here can be calculated based on the map. If we know where in the map we would be, it would allow us to automatically get our positioning based on height. Realistically speaking, its not tbe best. But its what we've got. 

#### Equations of motion of measured variables in terms of state variables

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

Since we are ignoring any rotation of the robot about its about the x or y axis,
$`\theta_{z, world} = \theta_{z, chassis}`$ and $`\sigma_{z, world} = \sigma_{z, chassis}`$.

### Measurement equation, h

```math
h(x) =
\begin{bmatrix}
v_{x, world} \cos{\theta_{z, world}} - v_{y, world} \sin{\theta_{z, world}}\\
v_{x, world} \sin{\theta_{z, world}} + v_{y, world} \cos{\theta_{z, world}}\\
\theta_{z, world}\\
\omega_{z, world}\\
\omega_{z, world}\\
\end{bmatrix}
```

### Jacobian of h

```math
\begin{bmatrix}
0 & 0 & \cos{\theta_{z, world}} & -\sin{\theta_{z, world}} & -v_{x, world} \sin{\theta_{z, world}} - v_{y, world} \cos{\theta_{z, world}} & 0\\
0 & 0 & \sin{\theta_{z, world}} &  \cos{\theta_{z, world}} &  v_{x, world} \cos{\theta_{z, world}} - v_{y, world} \sin{\theta_{z, world}} & 0\\
0 & 0 & 0 & 0 & 1 & 0\\
0 & 0 & 0 & 0 & 0 & 1\\
0 & 0 & 0 & 0 & 0 & 1
\end{bmatrix}
```
