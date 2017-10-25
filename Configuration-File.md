# XBotGUI
## Configuration File

Here are explained the different part of the xbotgui.xml file.

### visualization

The `frame` tag is used to have a list of possible fixed frame in the XBotGUI 3D render.

    <frames>

        <frame name="base_link"/>

        <frame name="Waist"/>

        <frame name="l_sole"/>

        <frame name="r_sole"/>

    </frames>

The `display` tag is used to add RViz displays to the render and to add the toggle button to enable/disable them. The list properties reflect RViz properties (pay attention to the names).

    <display name="point_cloud" type="rviz/PointCloud2">
        <property name="Topic" value="/multisense/lidar_points2"/>
        <property name="Style" value="Points"/>
        <property name="Size (Pixels)" value="3.0"/>
        <property name="Alpha" value="0.1"/>
    </display>

### modules

The `module` tag is used to define module dependencies and add additional commands to the modules. The enabled modules are read from the yaml configuration file passed when XBotGUI is launched.

    <module name="MYPlugin">
        <dependencies>
            <plugin name="PluginToBeStartedFirst"/>
            <plugin name="PluginToBeStartedThen"/>
        </dependencies>

        <command_block>
            <command type="object_pose" topic="MYPlugin_object_pose" interactive_marker="valve"/>
            <command type="goal" topic="MYPlugin_goal"/>
            <command type="object_sequence" topic="MYPlugin_sequence" interactive_markers_sequence="feet"/>
        </command_block>
        <command_block>
            <command type="cmd_service" name="MYPlugin_success"/>
            <command type="string" topic="hand_selection" name="MYPlugin_cmd"/>
        </command_block>
    </module>

The plugins in the dependencies tag will be started before the user plugin in the same order of the configuration file.

Commands can be in command blocks (at least one is needed) to be graphically grouped.

Supported commands:
- `goal`
- `string`
- `click`
- `gaze`
- `cmd_service`
- `object_pose`, coupled to a `interactive_marker`.
- `object_sequence`, coupled to a `interactive_markers_sequence`.

### utilities

The `utils` tag can be used to load utilities in the GUI.

    <utils>
        <util name="trajectory_utils"/>
    </utils>

Supported utilities:
- `trajectory_utils`

### interactive_markers

The `interactive_marker` tag can be used to add 3D interactive objects, the `object_pose` command is linked to a interactive_marker server (they must have the same name). Different `object` can be defined in the `interactive_marker` tag.

    <interactive_marker name="valve">
        <object name="valve">
            <property name="scale_x" value="0,01"/>
            <property name="scale_y" value="0,01"/>
            <property name="scale_z" value="0,3"/>
            <property name="id" value="0"/>
            <property name="type" value="visualization_msgs::Marker::CYLINDER"/>
            <property name="mesh" value=""/>
        </object>
    </interactive_marker>

### interactive_markers_sequence

The `interactive_markers_sequence` tag can be used to add a sequence of 3D interactive objects, the GUI exposes the same methods of the classical interactive_markers. Different object can be used to create a repeated sequence (e.g. left foot, right foot, left foot, right foot ...).

    <interactive_markers_sequence>
        <interactive_marker name="im_s">
            <object name="object_1">
            ...
            </object>
            <object name="object_2">
            ...
            </object>
        </interactive_marker>
    </interactive_markers_sequence>