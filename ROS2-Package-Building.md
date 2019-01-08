# ROS2 Package Building

Notes:

* There is no "clean" verb. Cleaning seems to consist of deleting the install directory.
* Sourcing `install/local_setup.bash` sources the current workspace
* Sourcing `<package>/local_setup.bash` sources that package
* Sourcing `install/setup.bash` sources current workspace and its dependencies

## Clang Compiler
We use the clang compiler. Add these environment variables to ensure ROS2 uses clang:

```bash
export CC=clang
export CXX=clang++
```

## Building with Colcon

See the [ROS2 Colcon Tutorial](https://index.ros.org/doc/ros2/Tutorials/Colcon-Tutorial/) for basic tutorial.

The typical build for the whole system: 
`colcon build --symlink-install --packages-ignore qt_gui_cpp rqt_gui_cpp ros1_bridge rviz2 rviz_default_plugins test_communication --cmake-force-configure`

Removing `rviz2`, `rviz_default_plugins`, and `test_communication` substantially reduce system build time.

Typical build for single package:
`colcon build --symlink-install --cmake-force-configure <package>`

These packages error when built with clang: opensplice_cmake_module rmw_connext_cpp rmw_connext_shared_cpp rmw_opensplice_cpp rosidl_typesupport_connext_c rosidl_typesupport_connext_cpp rosidl_typesupport_opensplice_c rosidl_typesupport_opensplice_cpp

## Tips and Tricks

Add this to your `.bashrc`:
`alias colcon="colcon --cmake-force-configure"`
