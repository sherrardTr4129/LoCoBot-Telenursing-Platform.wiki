You can use these procedures to run or test a web GUI interface from the same machine on which your LoCoBot backend control software is running.

First, start the simulation as described in the [Simulation](https://github.com/sherrardTr4129/LoCoBot-Telenursing-Platform/wiki/Simulation) tutorial.

In a new terminal, source your python environment:

>> source ~/pyenv_pyrobot_python2/bin/activate

or 

>> load_pyrobot_env

Start the web front-end server, passing the local machine address as an argument:

>> python ~/low_cost_ws/src/LoCoBot-Telenursing-Platform/cross_domain_web_interface/src/web_backend.py http://localhost:12345

Run the web GUI to view LoCoBot video and control the robot:

Open ~/low_cost_ws/src/LoCoBot-Telenursing-Platform/cross_domain_web_interface/web/html/joy.html in your browser.  The GUI should open and connect to the locally-running simulation, and you can now see the robot's video on the website and control the robot via the joysticks.
