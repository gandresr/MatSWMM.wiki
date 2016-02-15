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


## Python

## LabVIEW