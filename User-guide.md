# User guide

## Hyperparameters

The parameters that define the general aspects of the mission to accomplish are defined in the main script of the master node under the dictionary variable "hyperparameters".

| Hyperparameter | Definition |
|     :---:    |     :---:      |
| world  | Name of the folder where world definition is |
| subworld  | Name of JSON file inside the specified world folder |
| mission  | Name of the folder where mission definition is |
| submission  | Name of JSON file inside the specified mission folder |
| n_dataset  | Number of the dataset to create |
|n_simulation| Number of simulation where to start instide the dataset|
|N_uav| Number of aerial vehicles to be aware of|
|N_obs| Number of static obstacles to be aware of|
|path_length| Length of the path for roles that follow one|
|solver_algorithm| Algorithm for obstacle-avoiding|
|N_iter| Bunch of simulations developed in the defined dataset|
|smach_view| Flag to decide if smach introspector is actived|


## World definition

The world structure follows a tree definition implemented in JSON format. Each tree depth level has particular features to be defined gathers its child elements. Those levels and its definition are:

### Scenario

This is the top level. Every element of the world descends from it.

| Feature | Definition |
|     :---:    |     :---:      |
| world_boundaries  | Maximum limits on three axes referred to the global origin |
| volumes | List of sets of geometries |

### Volume

The elements positioned on the full world are gathered in volumes, all referenced to a common frame.

| Feature | Definition |
|     :---:    |     :---:      |
| name | Maximum limits on three axes referred to the global origin |
| prefix | List of sets of geometries |
 prefix | List of sets of geometries |


## Mission definition


## UAV configuration