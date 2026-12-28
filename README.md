# 5-DOF Robot Arm

A mechanical design for a robotic arm with five degrees of freedom, modelled in Onshape. The parts are included in formats for 3D printing, SolidWorks and other CAD software.

![Front view of the arm assembly in Onshape](Screenshot.png)

[Open the model in Onshape](https://cad.onshape.com/documents/ea1968bf1f93a7b7128dfc4e/w/ed606135b0eac99c5626c661/e/9ea1401845a2349fb8ab942e)

## Joints

| Joint | Motion | Purpose |
|---|---|---|
| Base | Yaw | Turns the whole arm |
| Shoulder | Pitch | Raises and lowers the first link |
| Elbow | Pitch | Moves the second link |
| Wrist 1 | Pitch | Tilts the wrist |
| Wrist 2 | Roll | Rotates the tool |

The joints are revolute mates, so the assembly can be moved in Onshape to check its range.

## Files

| Folder | Format | Use |
|---|---|---|
| `Part Studio .stl/` | STL | 3D printing |
| `sldw/` | SLDPRT | SolidWorks |
| `Assembly 1/` | Parasolid | Other CAD software |

`Project.html`, `Robot Arm.html` and `Project files_files/` are a saved copy of the Onshape web page and are not needed to use the model.

## Limitations

This is a mechanical model in millimetres. It has no electronics, and its load capacity has not been analysed.

## Next steps

- Add mounts for specific servo motors
- Export a URDF for simulation in ROS 2
- Connect it to the [Robot Arm Control Panel](https://github.com/wwcli3c/Robot-Arm-Control-Panel)

## License

Free to use and modify for non-commercial or educational purposes.
