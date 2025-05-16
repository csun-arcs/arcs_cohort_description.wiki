# {{ repo_name }} Package Documentation

The `{{ repo_name }}` package provides the description of the CSUN ARCS CoHORT rover, including its URDF model and sensor configurations, for use in ROS 2. It enables users to simulate and visualize the robot in RViz and Gazebo.

## Launch Files

Below is a list of available launch files in this package:

{% for file in launch_docs %}
- `{{ file.title }}`: [{{ file.name[-3] }}]({{ file.name[:-3] }})
{% else %}
_No launch files found._
{% endfor %}