# Openai ROS in Local PC (not RDS)   

**Site for openai ros : [Here](https://bitbucket.org/theconstructcore/openai_ros/src/kinetic-devel/)**   
**Site for setting in Local Pc : [Here](https://answers.ros.org/question/304330/openai_ros-example-in-local-computer-does-not-work/)**

1. Download openai_ros pkgs
```bash
cd ~/openai_ws/src
git clone https://bitbucket.org/theconstructcore/openai_ros.git
cd ~/openai_ws
catkin_make
source devel/setup.bash
rosdep install openai_ros   
```

2. Download openai_examples_projects pkgs
```bash
cd ~/openai_ws/src
git clone https://bitbucket.org/theconstructcore/openai_examples_projects.git
cd ~/openai_ws
catkin_make
source devel/setup.bash
```

3. Download Turtlebot2Maze pkgs, and set branch.   
```bash
cd ~/sim_ws/src
git clone https://bitbucket.org/theconstructcore/turtlebot.git
cd ~/sim_ws/src/turtle
git fetch && git checkout kinetic
cd ~/sim_ws
catkin_make
source devel/setup.bash
```

4. Download open_ai_gym_construct pkgs
```bash
cd ~/sim_ws/src
git clone https://bitbucket.org/theconstructcore/open_ai_gym_construct.git
cd ~/sim_ws
catkin_make
source devel/setup.bash
```

5. Launch gym_construct
```bash 
sim_ws$ roslaunch gym_construct main.launch 
```

6. Launch rl algorithm
```bash 
openai_ws$ roslaunch openai_examples_projects start_training.launch 
```
