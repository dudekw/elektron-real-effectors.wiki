This repository consists of Elektron robot real effectors interfaces.

**Available ROS interfaces:** 

The physical robot is controlled by real effector -- elektron_base. This is a ROS node that subscribes to command velocity ROS topic: `/cmd_vel` and publishes odometry information to the `/odom` topic.

**Parameters:** 


| Name | type | description | typical value | 
|------|:------:|-------------|:---------------:|
| drivesDriverAddress | `<string>` | Address of robot drives driver | /dev/ttyUSB0| 
| sendLoopExecuteRate | `<double>` |   |200| 
| readDeviceVitalsRate | `<double>` |   |10| 
| axleLength | `<double>` |   |0.314| 
| encoderTicks | `<double>` |  Wheels encoders resolution |5000| 
| wheelDiameter | `<double>` |  Diameter of robots wheels |0.1| 
| regulatorRate | `<double>` | Rate of the base controller  |100| 
| commandTimeoutTime | `<double>` |  |3| 
| timeoutCommandSendTime | `<double>` | |1| 
| publishOdometryTF | `<bool>` | If setted, `/odom` transform is being published |true| 

**Exemplary .launch file:** 
```xml
<launch>
	<!-- load base controller -->
	<node name="elektron_base" pkg="elektron_real_effectors" type="elektron_base_re" respawn="true">
		<param name="drivesDriverAddress" type="string" value="/dev/ttyUSB0" />
		<param name="sendLoopExecuteRate" type="double" value="200" />
		<param name="readDeviceVitalsRate" type="double" value="10" />
		<param name="axleLength" type="double" value="0.314" />
		<param name="encoderTicks" type="double" value="5000" />
		<param name="wheelDiameter" type="double" value="0.1" />
		<param name="regulatorRate" type="double" value="100" />
		<param name="commandTimeoutTime" type="double" value="3" />
		<param name="timeoutCommandSendTime" type="double" value="1" />
		<param name="publishOdometryTF" type="bool" value="true" />
		<remap from="cmd_vel" to="/elektron/mobile_base_controller/cmd_vel"/>
	</node>
</launch>```