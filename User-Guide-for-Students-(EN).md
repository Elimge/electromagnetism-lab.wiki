_View this page in [Español](Guía-de-Uso-para-Estudiantes-(ES))_

---

This guide will teach you how to navigate and use all the features of the Virtual Electromagnetism Laboratory.

### The Interface

The application is divided into three main areas. *(It's recommended to add a screenshot of your app here and annotate each part).*

1.  **Header**: At the top, you will find the application title and navigation links to switch between the `Simulation`, `Theory`, and `About` pages.
2.  **Controls Panel**: Located in the top-left corner (on the desktop version), this panel contains all the interactive controls to modify the simulation.
3.  **3D Viewport**: This takes up most of the screen. It is the space where you can see and manipulate the 3D models.

### Basic Controls

*   **Move the Camera**:
    *   **Rotate**: Left-click and drag the mouse over the 3D viewport.
    *   **Zoom**: Use the mouse wheel (scroll) to zoom in or out.
    *   **Pan**: Right-click and drag to move the camera sideways.
*   **Change Theme**: Use the button with the sun ☀️ or moon 🌙 icon in the header to switch between light and dark mode.
*   **Change Language**: Select `ES` or `EN` in the header to change the interface language.

### The Simulation: Understanding What You See

This is the core of the tool, where physics comes to life.

#### 1. Scenario Selection

In the Controls Panel, you can switch between three fundamental scenarios:

*   **Straight Wire**: Simulates an infinitely long conductor carrying a current.
*   **Circular Loop**: Simulates a single, circular loop of wire.
*   **Solenoid**: Simulates a coil with multiple turns of wire.

#### 2. The Current Control

*   The **"Current"** slider allows you to adjust the intensity of the electric current flowing through the conductor, measured in Amperes (A).
*   You can use **positive** values (current flowing in the +Y direction) or **negative** values (current flowing in the -Y direction). Notice how this inverts the direction of the magnetic field.

#### 3. What Do the Elements in the 3D Viewport Represent?

*   **The White Sphere (Measurement Point)**: This sphere represents a virtual "sensor." It is the exact point in space `P(x, y, z)` where the application is calculating the magnetic field in real-time.
    *   **Interaction**: You can move it! Click on the sphere and drag it to a new position. This allows you to explore how the magnetic field changes in different locations.
        *   In the **Straight Wire** scenario, you can move it freely in the horizontal (XZ) plane.
        *   In the **Circular Loop** and **Solenoid** scenarios, you can move it along the vertical (Y) axis to analyze the field on its axis of symmetry.

*   **The Red Arrow (Magnetic Field Vector)**: This arrow is the visualization of the magnetic field (**B**) at the location of the white sphere.
    *   **Direction**: The arrow points in the direction of the magnetic field, following the right-hand rule.
    *   **Magnitude**: The length of the arrow is **proportional** to the strength (magnitude) of the magnetic field. If the field is stronger, the arrow is longer. If it is weaker, it is shorter. When the current is zero or the point is very far away, the arrow disappears.

The interaction of dragging the sphere and seeing how the arrow changes is the key to this tool. It allows you to build an intuition about the shape and strength of magnetic fields.