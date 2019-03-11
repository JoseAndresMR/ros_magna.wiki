# Worlds and Missions examples

## Example 1:

Simulation of 2 PX4 Iris. UAS 1 Follows a path, UAS 2 follows UAS 1 at different relative positions.

1. Open /magna/Code/Scripts/Manager.py
2. Change some values of world_definition dictionary at the top of the script:
```
**Key**                 **Value**
 World :                Delivery
 Subission :            Delivery
 Mission :              Delivery
 Submission:      2UAVs_follow_ap_safe
 n_uav:                    2
```

3. Execute next lines in two different terminals:

```
$ cd magna
Terminal 1:
   $ roslaunch magna Master_spawner.launch
Terminal 2:
   $ rosrun smach_viewer smach_viewer.py
```

