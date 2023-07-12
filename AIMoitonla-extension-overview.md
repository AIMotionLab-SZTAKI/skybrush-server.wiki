The AiMotionlab extension does two things:
 - Parses the pose of non-uav objects and broadcasts them to the crazyflies
   - For information regarding the first task of the extension (broadcasting passive objects' pose), visit this wiki page: [Broadcasting passive objects' pose to the crazyflie drones](https://github.com/AIMotionLab-SZTAKI/skybrush-ext-aimotionlab/wiki/Broadcasting-passive-objects'-pose-to-the-crazyflie-drones)
 - Listens on a TCP port and handles custom commands incoming on this port, mainly in order to upload trajectories to drones that are already performing a show
   - For information regarding the second task of the extension (uploading custom trajectories), visit this wiki page: [Handling TCP commands & uploading custom trajectories](https://github.com/AIMotionLab-SZTAKI/skybrush-ext-aimotionlab/wiki/Handling-TCP-commands-&-uploading-custom-trajectories)

