# User guide

## Hyperparameters

The parameters that define the general aspects of the mission to accomplish are defined in the main script of the master node under the dictionary variable "hyperparameters".

| Key | Definition |
|     :---:    |     :---:      |
| 'world'  | 'Delivery'     |
| 'subworld'  | 'Delivery'     |
| 'mission'  | 'Delivery'     |
| 'submission'  | '2UAVs_follow_ap_safe'   |
| 'n_uav'  | 2   |
|||
|||

        self.hyperparameters = {
        'world'              :                   "Delivery",                    # Type of the world or sceneario created
        'subworld'           :                   "Delivery",
        'mission'            :                   "Delivery",                    # Global mission that characterizes every UAV's role
        'submission'         :                   "2UAVs_follow_ad_safe",
        'n_dataset'          :                       1,                       # Number of the dataset to create
        'n_simulation'       :                       1,                       # Number of simulation where to start instide the dataset
        'N_uav'              :                       2,                       # Number of aerial vehicles that take part in the simulations
        'N_obs'              :                       1,                       # Number of obstacles placed onto some kind of scenarios
        'path_length'        :                       10,                       # Length of the path for roles that follow one
        'solver_algorithm'   :                    "simple",                    # Algorithm for path-avoiding
        'N_iter'             :                      200,                      # Bunch of simulations developed in the defined dataset
        'communications'     :                    "direct",                   # Kind of communications between UAVs
        'heading_use'        :                     False,                     # Flag to decide if heading is controlled
        'depth_camera_use'   :                     False,                     # Flag to decide if the info from depth camera is used
        'smach_view'         :                     True,                      # Flag to decide if smach introspector is actived
        }


## World definition


## Mission definition


## UAV configuration