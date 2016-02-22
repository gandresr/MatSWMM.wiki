## Matlab

#### swmm_open
> 
> This SWMM function opens the files required to run a swmm simulation in Matlab
> 
> ```matlab
> swmm.open(p)
> % p: path to the input file .inp
> ```

#### start
> 
> This SWMM function starts a SWMM simulation. It raises an exception if there is an error.
> 
> ```matlab
> swmm.start(w)
> % w: constant related to the write report file option
> ```

#### run_step 

> This SWMM function advances the simulation by one routing time step. It raises an exception if there is an error.
> 
> ```matlab
> t = swmm.run_step
> % t: elapsed time in hours
> ```

#### end_sim

> This SWMM function ends a SWMM simulation. It raises an exception if a SWMM simulation has not been started

> ```matlab
> swmm.end_sim
> ```

#### report

> This SWMM function writes the simulation results to report file. It raises an exception if a SWMM simulation has not been completed.
> 
> ```matlab
> swmm.report
> ```

#### close

> This SWMM function closes a SWMM project. It raises an exception if a SWMM simulation has not been completed.

> ```matlab
> swmm.close
> ```

#### get_mass_bal_error

> This SWMM function gets the mass balance errors of the simulation

> ```matlab
> e = swmm.get_mass_bal_error
> 
> % e: Values of the errors related to mass balance
> % e(1) run-off error | e(2) flow error | e(3) quality error
> ```

#### is_over

> This MatSWMM function determines if the simulation is over or not

> ```matlab
> e = swmm.get_mass_bal_error
> b = swmm.is_over

> % b: true if the simulation is over, i.e., if the current time
> % after initializing the simulation is equal to zero, false otherwise
> ```

#### step_get

> This MatSWMM function retrieves the values of an specific property of multiple objects while running the simulation

> ```matlab
> val = swmm.step_get(ids, attr, un)
>
> % ids: string(cell) with ID(s) of the object(s), as saved in SWMM
> % attr: constant related to the attribute of the object
> % un: constant related to the units of the attribute that is going to be retrieved
> % val: requested value
> ```

#### get_from_input

> This MatSWMM function returns the value of the attribute in the input file

> ```matlab
> val = swmm.get_from_input(p, id, attr)
>
> % p: path to input file
> % id: ID of the object, as saved in SWMM
> % attr: constant, related to the attribute of the object
> % val: this is the value of the attribute being sought in the input file
> ```

#### get_all

> This MatSWMM function returns all the objects of a certain type (e.g., NODES, LINK, SUBCATCH, STORAGE, OUTFALL, JUNCTION) and the value of one of their properties

> ```matlab
> [ids, values] = swmm.get_all(p, type, attr)
>
> % p: path to input file
> % type: constant related to the type of the objecs
> % attr: constant related to the attribute of the objects
> % ids: IDs of the group objects that was requested
> % values: values of the property of the group of objects
> ```

#### modify_settings

> This MatSWMM function modifies the setting of several orifices during the simulation

> ```matlab
> swmm.modify_settings(ids, settings)
>
> % ids: IDs of the orifices as saved in SWMM
> % settings: vector with the values of the settings
> ```

#### modidfy_input
> This MatSWMM function modifies a specific attribute from the
> input file. Currently it is only compatible with the following
> parameters:
> INVERT (nodes), DEPTH (nodes, links)

> ```matlab
> swmm.modify_input(p, id, attr, val)

> % p: path to the input file
> % id: ID of the object that is going to be changed
> % attr: constant related to the attribute of the objects that is going to be changed
> % val: value of the attribute that is going to be changed

#### run_simulation

> This MatSWMM function runs a SWMM simulation

> ```matlab
> [e, d] = swmm.run_simulation(p)

> % p: path to the input file
> % e: vector of errors
> % e(1) run-off | e(2) flow rounting | e(3) water quality
> % d: duration in seconds of the simulation
> ```

#### initialize

> This MatSWMM function simplifies the initialization process of SWMM using two functions {open, start}

> ```matlab
> swmm.initialize(p)

> % p: path to the input file
> ```

#### save_results

> This MatSWMM function saves all the results of the simulation in csv files, organized in 4 folders in the workspace directory. The folders are related to the type of objects (Link, Node, Subcatch). A folder called 'Time' with information of the step size is alse saved.

> ```matla
> swmm.save_results
> ```

#### finish

> This MatSWMM function compacts the _close_ and _end_ functionalities

> ```matlab
> swmm.finish
> ```

#### total_flooding

> This MatSWMM function calculates the total flooding in the Urban Drainage System, after a simulation

> ```matlab
> f = swmm.total_flooding
> % f: total flooding [m^3/s]
> ```

#### read_results

> This MatSWMM function retrieves the results of an specific type of object after the simulation.

> Compatible attributes with Subcatchments: PRECIPITATION, RUNOFF

> Compatible attributes with Nodes: INFLOW, FLOODING, DEPTH, VOLUME

> Compatible attributes with Links: FLOW, DEPTH, VOLUME, CAPACITY

> ```matlab
> [t, val] = swmm.read_results(id, type, attr)

> % id: IDs of the objects
> % attr: constant related to the attribute of the requested object
> % t: vector with time in hours
> % val: vector with the requested data
> ```

#### get_time

> This MatSWMM function returns the current hour of the simulation

> ```matlab
> t = swmm.get_time
> % t: current time of the simulation in hours
> ```

#### get

> This MatSWMM function returns the value of an attribute of an object, during the simulation

> ```matlab
> val = swmm.get(id, attr, un)

> % id: ID of the object, as saved in SWMM
> % attr: constant related to the attribute of the object
> % un: constant related to the units of the attribute that is going to be retrieved
> % val: value of the attribute being sought
> ```

#### get_incidence_matrix

> This MatSWMM function returns the graph representation of the network

> ```matlab
> [I, nodes, links] = swmm.get_incidence_matrix(p)

> % p: path to the input file .inp
> % I: incidence matrix
> % nodes: ordered list of nodes related to the rows of I
> % links: ordered list of links related to the columns of I
> ```



## Python

## LabVIEW