# Python Physics Projects

(-_-)

Two interactive Python projects I created to explore physics through visual simulations: **mirror reflection** and **vector addition**.

Both programs use Tkinter and run locally as desktop applications without requiring an internet connection or browser.

## About

I built these projects to experiment with physics beyond the static diagrams in our textbooks. Being able to move objects, adjust values, and add vectors makes it easier to understand how the equations relate to their graphical representations.

The programs are completely independent, allowing either script to be launched, studied, or modified separately.

## Projects

| Project | Topics | Interface |
|---|---|---|
| [Mirror and Ray Diagram Simulator](physics%20mirror%20school%20project.py) | Concave mirrors, plane mirrors, ray reflection, and image formation | Desktop GUI |
| [Vector Addition Visualizer](physics%20vectors%20school%20project.py) | Vector components, resultant magnitude, and direction | Desktop GUI |

---

## 1. Mirror and Ray Diagram Simulator

**Source:** [`physics mirror school project.py`](physics%20mirror%20school%20project.py)

An interactive simulator for exploring how light reflects from **concave** and **plane** mirrors. The main canvas displays the mirror, light rays, and image position, while a separate preview illustrates image orientation and magnification.

### Physics Behind the Simulator

The concave mirror uses a fixed radius of curvature (R) and the following equations:

- **1/f = 1/Do + 1/Di**
- **f = R/2**

The image position and sign depend on the object's distance from the mirror.

In plane mirror mode, the virtual image forms at the corresponding distance behind the mirror.

The program is intended as an educational visualizer rather than a complete optical ray-tracing engine. Some rays are diagram constructions, and extreme values may extend beyond the visible canvas.

### Features

- Switch between concave and plane mirrors.
- Move the object using the **Do** (Object Distance) slider.
- Modify the displayed mirror **Height**.
- Add additional reflected rays using **Extra rays**.
- View the focal point and center of curvature where applicable.
- Display focal length, object distance, and image distance.
- Observe changes in image orientation and magnification.

### Screenshots

#### Concave mirror

The diagram displays reflected rays, the focal point (F), center of curvature (C), and the calculated image. The right-hand preview illustrates image orientation and magnification.

![Concave mirror ray diagram and controls](screenshots/concave-mirror.png)

#### Plane mirror

The incident rays, reflected rays, and their extensions demonstrate the formation of a virtual image behind the mirror.

![Plane mirror ray diagram and controls](screenshots/plane-mirror.png)

### Usage

1. Launch the mirror simulator.
2. Choose either **concave** or **plane** mirror mode.
3. Adjust **Do** to change the object's position.
4. Modify **Height** and **Extra rays** as needed.
5. Observe how the ray diagram and calculated image respond.

---

## 2. Vector Addition Visualizer

**Source:** [`physics vectors school project.py`](physics%20vectors%20school%20project.py)

A graphical tool for entering, plotting, and adding multiple vectors. Each vector is separated into horizontal and vertical components, which are then combined to determine the resultant magnitude and direction.

### Calculations

Each vector is separated into two components:

- **x = magnitude × cos(angle)**
- **y = magnitude × sin(angle)**

The components are added together to obtain Rx and Ry.

The resultant magnitude and direction are calculated using:

- **R = √(Rx² + Ry²)**
- **Direction = atan2(Ry, Rx)**

### Features

- Specify the number of vectors.
- Enter each vector's magnitude (labeled **speed**) and angle in degrees.
- Plot individual vectors from the origin on a coordinate grid.
- Calculate the total horizontal (**Rx**) and vertical (**Ry**) components.
- Display the resultant magnitude and direction.
- Draw an additional line in the opposite direction.
- Clear the workspace and enter a new set of vectors.

### Screenshots

#### Entering vector properties

Enter the magnitude and angle of each vector through the input window. Magnitude is labeled as speed within the application.

![Vector magnitude and angle input window](screenshots/vector-inputs.png)

#### Building the graph

Vectors appear on the coordinate grid as they are entered. The screenshot below shows the graph during the entry of the fourth vector.

![Vector graph during entry of the fourth vector](screenshots/vector-entry-and-graph.png)

#### Viewing the results

After entering all vectors, the application displays the completed graph alongside the calculated resultant magnitude and angles.

![Vector resultant magnitude and angles result window](screenshots/vector-result.png)

### Usage

1. Launch the vector visualizer.
2. Enter the number of vectors and press **Submit**.
3. Provide the magnitude and angle of each vector in the input window.
4. Repeat until every vector has been entered.
5. Examine the completed graph and calculated results.
6. Select **Clear** to reset the program.

### Limitations

The current input validation accepts only nonnegative whole numbers for magnitudes and angles. Decimal values and negative angles are not supported.

The results also include an angle offset by 180°, so make sure to distinguish between the displayed arrows and their directions.

The application is designed for educational purposes rather than precision measurements.

---

## Requirements

- Python 3
- Tkinter

Both programs rely entirely on Python's standard library, including `tkinter` and `math`. The mirror simulator also uses `sys` and `traceback`.

No external Python packages or `requirements.txt` are needed. Some Linux distributions may require installing Tkinter separately through the `python3-tk` package.

## Running the Programs

Download or clone the repository, open the project directory, and run either script:

```bash
python "physics mirror school project.py"
```

```bash
python "physics vectors school project.py"
```

Windows users can also use `py` instead of `python`.

## License

No license has been specified for this repository yet. A `LICENSE` file can be added to define reuse and distribution permissions.
