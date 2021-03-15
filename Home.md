Welcome to the DeepToot wiki!

DeepToot is a development environment and testing platform for the RLBot GUI! Still in it's early stages so far, DeepToot has the ability to dynamically update classes on the bot side with the use of socket communication between a bot and a GUI. This will allow for method/parameter adjustment in real time on the bot to test out different control algorithms and control parameters as well as higher level "brain" algorithms to determine trajectories/decisions to be made for the bot. (Think game theory level) It also is being designed to test "scenarios" where you can place the entire game into a state and see how the bot will perform as certain task. Eventually this could become a modular system for applying control systems to a wide variety of real world systems such as mobile robots, robotic arms, drones, rockets, or whatever! 

DeepToot also has the beginnings of some NeuralNetwork fabrication and training frameworks using tensorflow while extracting data from saved replays to train these networks. (Still in infancy).

The ultimate goal of DeepToot is a learning tool for many things involving software development methods and design patterns; Optimal Control models; practical control algorithms (such as PID, Sliding mode control, MPC, proportional navigation[think missile interception], and maybe some novel approaches for things like optimal state transisitions); advanced applied mathematics such as differential geometry and optimization on manifolds; and a general framework to learn the complexities of developing control systems for non-trivial dynamical systems (such as, dribbling/air-dribbling, discontinuous dynamical systems (jumping, dashing, powerslide), multi-object dynamical systems [ball-car]).

Once many of these control methods are implemented and working (which will probably take my entire life haha), I hope to be able to do real-time behavioral modelling of the opponent, for the bot to determine things like "should I go for boost or ball", "should I wait?", "should I fake", "dribble?".

At some point soon I hope to be able to invite students to collaborate and do research on some of the controls topics through the use of this interface and the RLBOTGUI. Maybe implement some novel control algorithms from published papers. ::crosses fingers::

