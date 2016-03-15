SWMM is an open source platform that is used for planning, analysis and design of related to stormwater runoff, combined and sanitary sewers, and other drainage systems in urban areas. The program allows its users, through an interface, to model a drainage network, using objects such as conduits, storage units, subcatchments, among others. The user sets attributes for each element in the network and then, executes the calculation module of SWMM.

Due to the changes that the design of sewer systems is suffering today, because of the inclusion of actuators, control rules, and optimal design, SWMM has become a limited tool; despite of its rule-based control module. However, it has a big potential being an open source software. Thanks to this, it is possible to enhance its functionality in order to include new methods that allow its users to simulate optimization and control processes. 

Because of this, MatSWMM has been developed in order to bring new functionalities to the SWMM framework. This toolbox works as a co-simulation engine that retrieves information from SWMM during the simulation and allows to modify initial conditions, and attributes like an actuator setting or the maximum volume of an storage unit.

Furthermore, in order to make this tool scalable, it has been developed for three programming languages: Python, Matlab, and LabVIEW. The syntax for each tool is very similar, so it is easy to migrate from one to another depending on the type of project is going to be developed. It is worth to say that this toolbox requires little effort to be learnt if the user has worked with SWMM before. Nevertheless, some knowledge about the framework, and the programming language is required.

## How does SWMM work?

For the purpose of this manual, the complete explanation of the computational methods and the base model used by SWMM is not going to be explained; it can be checked in the SWMM 5 User's Manual which is available on the [SWMM Website](https://goo.gl/YBD3Ss). However, it is important to note that SWMM is a phisically based, discrete-time simulation model which is based on principles of conservation of mass, energy, and momentum. As a discrete-time tool its algorithm finds _n_ solutions, for the flow routing problem in _n_ time intervals, for a time window and initial conditions defined by the user. With that in mind, it is possible to understand how SWMM makes its calculations checking the whole process; there are seven subprocesses which make up the  simulation algorithm as it is shown below.

![SWMM algorithm](https://writelatex.s3.amazonaws.com/mygzdtgksvfn/uploads/216/4793278/1.png)

* **Open SWMM files**: SWMM opens three files along the simulation, the input file _.inp_ that contains all the information about the model, the report file _.rpt_ which contains a status report of the results, and the output file _.out_ that is a binary file with the numerical results of a successful simulation.
* **Start simulation**: the internal parameters of the program are initialized.
* **Run step**: advances the simulation by one routing time step.
* **End subprocesses**: all the computing systems and subprocesses of SWMM are ended.
* **Calculate mass balance error**: at the end of a simulation SWMM calculates three errors based on the mass conservation principle, the runoff error, the flow routing error, and the quality routing error.
* **Write report**: SWMM writes the information for the output and report files.
* **Close SWMM**: the files used by SWMM are closed. The simulation is over.

## How does MatSWMM work?

MatSWMM has been created as an additional module of the SWMM computational engine in order to preserve the code integrity. It has been compiled as a DLL, so it can be compatible with C-based programming languages. Additionally, some of the DLL functions that were created by the US-EPA were reused. Taking this into consideration, in order to enhance the functionality of MatSWMM, following the style that has been used so far, you can download the original code of SWMM from the [SWMM Website](https://www.epa.gov/water-research/storm-water-management-model-swmm) and the toolbox C files from the [Toolbox Repository](https://github.com/water-systems/MatSWMM).