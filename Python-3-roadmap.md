_Phenix aims for 2020 (= [Python 2.7 EOL](https://pythonclock.org/))_

_DIALS aiming for end of ~2018ish_

_bootstrap --python3 flag end 2017/early 2018, as this is the only way to do testing. This will have to include wxPython4_

### package migration checklist
1. all tests pass when configured with ```libtbx.configure --python3warn=fail```
2. all files are [syntax compatible to Python 3.x](https://github.com/cctbx/python3/blob/master/README.md)
3. all tests pass with Python 3.x

For number 1 all warnings in dependent code in other modules need to be fixed. Number 2 can be done independently of progress in other modules.

For each point it is essential that it is not achieved only once, but once achieved it is then enforced by automated testing. In the table below the first icon shows the current status of the checklist item, and the second icon shows whether this is covered by automated testing.

### migration status
module | 1. | 2. | 3.
--- | --- | --- | ---
annlib | :question::red_circle: | :white_check_mark::red_circle: | :red_circle::red_circle:
boost | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
cbflib | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
ccp4io | :question::red_circle: | :white_check_mark::red_circle: | :red_circle::red_circle:
cctbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
chiltbx | :question::red_circle: | :white_check_mark::red_circle: | :red_circle::red_circle:
cma_es | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
crys3d | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
dials | :question::red_circle: | :white_check_mark::white_check_mark: | :red_circle::white_check_mark:
dlstbx | :red_circle::red_circle: | :white_check_mark::white_check_mark: | :red_circle::red_circle:
dxtbx | :question::red_circle: | :red_circle::white_check_mark: | :red_circle::white_check_mark:
fable | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
gltbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
i19 | :question::red_circle: | :white_check_mark::white_check_mark: | :red_circle::red_circle:
iota | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
iotbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
libtbx | :red_circle::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
mmtbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
omptbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
prime | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
rstbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
scitbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
simtbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
smtbx | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
spotfinder | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
tbxx | :question::red_circle: | :white_check_mark::red_circle: | :red_circle::red_circle:
ucif | :question::red_circle: | :white_check_mark::red_circle: | :red_circle::red_circle:
xfel | :question::red_circle: | :red_circle::red_circle: | :red_circle::red_circle:
xia2 | :question::red_circle: | :white_check_mark::white_check_mark: | :red_circle::white_check_mark:
