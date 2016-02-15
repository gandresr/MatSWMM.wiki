## Matlab

#### swmm_open

###### This SWMM function opens the files required to run a swmm simulation in Matlab

```matlab
swmm.open(p)
% p: path to the input file .inp
```

---

#### start

###### This SWMM function starts a SWMM simulation. It raises an exception if there is an error.

```matlab
swmm.start(w)
% w: constant related to the write report file option
```

---

#### run_step 

###### This SWMM function advances the simulation by one routing time step. It raises an exception if there is an error.

```matlab
t = swmm.run_step
% t: elapsed time in hours
```

---

#### end_sim

###### This SWMM function ends a SWMM simulation. It raises an exception if a SWMM simulation has not been started

```matlab
swmm.end_sim
```

---

#### report

###### This SWMM function writes the simulation results to report file. It raises an exception if a SWMM simulation has not been completed.

```matlab
swmm.report
```

---

#### close

###### This SWMM function closes a SWMM project. It raises an exception if a SWMM simulation has not been completed.

```matlab
swmm.close
```

---

#### get_mass_bal_error

###### This SWMM function gets the mass balance errors of the simulation

```matlab
e = swmm.get_mass_bal_error

% e: Values of the errors related to mass balance
% e(1) run-off error | e(2) flow error | e(3) quality error
```

---

## Python

## LabVIEW