Current focus on:
* no link errors with `nx.obj`
* [Done] no link errors with `main.obj`
* [Done] no link errors with `skate.obj`
* [Done] no link errors with `skater.obj`

Current errors state:
* [293 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/663173485#step:5:5310) - 38 link errors for `nx.obj`
* [377 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/662542593#step:5:5444) - 5 link errors for `main.obj`
* [427 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/661222673#step:5:5428) - 27 link errors for `main.obj`
* [584 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/660777361#step:5:5519) - 5 link errors for `skate.obj`
* [720 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/660644175#step:5:5677) - 8 link errors for `skater.obj`
* [1342 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/635866793#step:5:5485) - 50 link errors for `skater.obj`
* [14 Build Error(s)](https://github.com/q4a/OpenTHUG/runs/635673714#step:5:2549) - add sk/* to build. Fix sk/main.cpp build - `skater.obj` focus
* [177 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/635386367#step:5:1408) - more cmake work. Add all platform folders - only link errors
* [264 Link Error(s)](https://github.com/q4a/OpenTHUG/runs/634456661#step:5:2226) - commented out all sk files to check link errors - only link errors
* [25 Build Error(s)](https://github.com/q4a/OpenTHUG/actions/runs/90871402) - fix includes - without 7 modules: `gel/components`, `gel/movies`, `gel/music`, `gel/soundfx`, `sk/gamenet`, `sk/scripting`, `sys/sio`
* [347 Build Error(s)](https://github.com/q4a/OpenTHUG/actions/runs/90858505) - fix includes - full code
* [157 Build Error(s)](https://github.com/q4a/OpenTHUG/actions/runs/90849643) - fix includes - without gel/soundfx, sk/scripting
* [173 Build Error(s)](https://github.com/q4a/OpenTHUG/actions/runs/90841265) - start counting errors - without `gel/soundfx`, `sk/scripting`


***
from sk/main.cpp:
```
Note to the adventurer:
Where does control go now? .... you may well ask
The above "modules" have simply been flagged as wanting to start, they have not actually started yet.
The code that actually runs them is called ultimately from "service_system" in mainloop.cpp
"service_system" iterates over the "system_task_list", and calls all the tasks in that list.
One of those tasks is the task returned by GetProcessModulesTask() which is added to the task list by the line:
	mlp_manager->AddSystemTask ( mdl_manager->GetProcessModulesTask() );
above.
The GetProcessModulesTask() returns (via some indirection), Mdl::Manager::process_modules and 
this function iterates over the modules registered with the module manager in part it checks
if (current->command == Module::vSTART), and if so, then it calls
	current->v_start_cb();
which in the case of the skate module is Mdl::Skate::v_start_cb
which does some initialization of the skate module and in the course of that, calls 
	Script::RunScript("default_system_startup");
	Script::RunScript("StartUp");	<<< but not on the CD version

The "Startup" script differs per person during development, but will typically look like:
	script startup
	    autolaunch level=load_sch game=career
	endscript

which calls a bunch of commands to ultimately load the level geometry,
parse the triggers in the "node array" 
and drop in the skater
and start skating.
phew
```
```
The following code is theoretical, as we actually never shut down the whole game
On the PS2, we use the script command "LoadExecPS2", which calls "ScriptLoadExecPS2" in cfuncs.cpp
which allows us to load another executable.
This would either be a demo or another game or it would be returning to the bootstrap loader.
```