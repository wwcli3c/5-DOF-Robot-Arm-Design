<p align="center"><img src="assets/banner.svg" width="100%" alt="5-DOF Robot Arm. A five-joint arm designed in Onshape, with files for 3D printing, SolidWorks and Parasolid."></p>

A mechanical design for a robotic arm with five degrees of freedom, modelled in Onshape. The parts are included in formats for 3D printing, SolidWorks and other CAD software.

<p align="center">
  <a href="#demo"><img src="assets/nav/demo.svg" width="32%" alt="Demo: The arm in motion"></a>
  <a href="#joints"><img src="assets/nav/joints.svg" width="32%" alt="Joints: Five degrees of freedom"></a>
  <a href="#files"><img src="assets/nav/files.svg" width="32%" alt="Files: STL, SLDPRT, Parasolid"></a>
</p>

<p align="center"><img src="https://img.shields.io/badge/Onshape-CAD-1b5faa?style=for-the-badge" alt="Onshape"> <img src="https://img.shields.io/badge/SolidWorks-CAD-d71920?style=for-the-badge" alt="SolidWorks"></p>

## Demo

<p align="center"><img src="assets/demo.gif" width="100%" alt="The arm turning at the base while the shoulder and elbow bend"></p>

<sub>Rendered from the STL files in this repository. The base, shoulder and elbow are moving; the colours are for illustration.</sub>

**[Open the model in Onshape](https://cad.onshape.com/documents/ea1968bf1f93a7b7128dfc4e/w/ed606135b0eac99c5626c661/e/9ea1401845a2349fb8ab942e)** to turn it and move the joints yourself.

## Joints

| Joint | Motion | Purpose |
|---|---|---|
| Base | Yaw | Turns the whole arm |
| Shoulder | Pitch | Raises and lowers the first link |
| Elbow | Pitch | Moves the second link |
| Wrist 1 | Pitch | Tilts the wrist |
| Wrist 2 | Roll | Rotates the tool |

The joints are revolute mates, so the assembly can be moved in Onshape to check its range.

![Front view of the arm assembly in Onshape](assets/screenshots/onshape-front-view.png)

## Files

| Folder | Format | Use |
|---|---|---|
| [`cad/stl/`](cad/stl) | STL | 3D printing. GitHub shows these in 3D |
| [`cad/solidworks/`](cad/solidworks) | SLDPRT | SolidWorks |
| [`cad/parasolid/`](cad/parasolid) | X_T | Other CAD software |

The parts are numbered from the base up: `01-base`, `02-shoulder`, `03-link`, `04-gripper`. `docs/onshape-export/` is a saved copy of the Onshape web page and is not needed to use the model.

## Limitations

This is a mechanical model in millimetres. It has no electronics, and its load capacity has not been analysed.

## Next steps

- Add mounts for specific servo motors
- Export a URDF for simulation in ROS 2
- Connect it to the [Robot Arm Control Panel](https://github.com/wwcli3c/Robot-Arm-Control-Panel)

## License

Free to use and modify for non-commercial or educational purposes.
