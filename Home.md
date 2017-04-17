# Introduction 

Idea: we want a way to have a high level language to create complex experiments with ease, while still being 
flexible
enough at a low level in order to adapt to the constant changes we make.
A few concepts:

**awg** the machine that makes the voltages that we send to the qubit. pulse: a sequence of voltages that can be
made/saved/sent to AWG, etc. A pulse is generally an entire experiment, i.e. reload, evolve, measure.

**pulsegroup:** a number of pulses that generally have something in common, and therefore are meaningful together
(maybe, measuring some evolution for 100 dierent times).

Our Pulse Control software has two global structure that contain most of the relevant information plsdata: a
global structure that contains information about the pulses we make. awgdata: a global structure that contains
knowledge of the awg and its parameters.

# plsdata 

Plsdata is a global struct that handles everything to do with pulses. It has fields:
**plsdata.datafile:** where plsdata gets saved

**plsdata.grpdir:** where the pulsegroups will ultimately get saved

**plsdata.tbase:** usually 1000, which means there will be 1000 AWG time steps per unit of time used in the pulsing
software (1 microsecond). This means the AWG has 1 ns resolution and we units of microseconds.

**plsdata.pulses:** is a struct array of templates for pulses. it has fields: data: struct array of elements from which
to build the pulse (i.e. 'meas'). Each field has a type (e.g. '@wait'), time, and val. The 'type' field will tell
the software how to interpret the time and val fields to construct the pulse.

**xval:** not often used, but a flag for the pulse

**taurc** deprecated, used when bias-Ts were in place

**name:** human readable name

**pardef:** an array that describes which elements from pulse.data are controlled. The first element in each row
signifies which element in pulse.data is controlled, and the second value designates what property is controlled.
Negative values mean data(x).time will be set and positive mean data(x).val For example, pardef = [5 -1; 5
2; 6 3] means that we will control data(5).time(1), data(5).val(2), data(6).val(3)

**trafofn:** a function that transforms human readable parameters into the pardef. More precisely, it transforms the
pulsegroup.params into the pardef (see below). For example, if pardef = [5 -1; 5 2; 6 3], the trafofn might be
pinf.trafofn = @(x) [x(2)*1e-3, x(1),x(1)] which would mean that there are two human readable parameters:
the first will get passed to data(5).val(2) and data(6).val(3), and the second will get multiplied by 1e-3 and
passed to data(5).time(1).

**format:** a string that says which format the pulse is in. usually 'elem'

# Defining a new pulse 

Do not simply append a pulse to the end of plsdata.pulses. We use a function called plsreg to handle that (along
with nice bookkeeping and error checking). plsreg is passed a struct with fields: data, pardef, trafofn,name, and is
also passed a plsnum (which index in plsdata.pulses should be assigned the new pulse). the 'data' field is a struct
array with fields 'type','time','val'. The syntax is

`plsreg(pinf,plsnum)`

See any of the pulsedef files for loads of examples.

Once a pulse template is made and is save in plsdata, we can construct a pulsegroup from it. A pulsegroup is s
combination of pulses that have something in common and will usually be run together. We do not add a single
pulse to the AWG, but rather we make pulsegroups.

# Dictionaries 

It is often useful to have a dictionary of pulse elements that can be called upon to create a pulse. In fact, most
of the time, this is all we do. For example, we might want a pulse.data.type to be generically a preparation, and
we can decide how to prepare the qubit for different scenarios. If pulse.data.type starts with '@' it signifies that
this element should be taken from a dictionary. When the pulse/pulsegroup is actually made, the dictionaries will
be called upon to ll in the blanks. Each qubit can have its own dictionary. We load the dictionaries with the
command pdload. For example:

`r = pdload('right')`

will load the dictionary for the right qubit into the variable r in memory. If changes are made, they can be saved
with:

`pdsave('right',r).`

Do not fear, the history of the dictionaries is saved. At the time when a group is made we will assign a pulse group
a dictionary from which it can draw elements. The dictionary can be simply

`group.dict ='right',`

or it can be more complex if there are special elements in the pulse. In the example above, we might have

`pulse.data.type ='@prep',`

and at the time that the group is made we might say

`group.dict = {'right',struct('prep','@adprep')}`

which will generically assign all unknown elements from the 'right' dictionary, and will use the right dictionary's
'adprep' in place of the 'prep' eld in the pulse.

# Pulse Groups 

Now it's time to make a pulse group. A simple pulsegroup is a struct with fields:

**pg.name:** a name that will also serve as the filename when the group is save pg.pulses: a number that says which
number pulse from plsdata.pulses should be used as a template.

**pg.xval:** a parameter that can be used to signify something special about the pulsegroup. For example, if this
group is to do a Ramsey experiment at epsilon= 3, then pg.xval might = 3.

**pg.params:** the values that should get filled into the parameters of a given pulse (probably with the aid of
pulse.trafofn. pg.dict: the dictionary from which pulse elements should be filled. It can be a string (e.g.
'right') or a cell array (see example above).

**pg.chan:** the channels (usually just 2) of the AWG that the pulse will be sent to.

**pg.varpar:** a column vector of the parameter to be varied. If this is single n-element column, then n pulses will
be created in the group by replacing the last pg.params with each of the pg.varpar. pg.varpar can also be a
m x n column vector, which will still create an n pulse group, but replace the last m elements in params with
the elements in pg.varpar.

**pg.cntl:** a string that tells the software how to interpret the pulse. it can be: 'loop': upon finishing a group the
AWG should return to the rst pulse in the group 'pack': pack all the pulses in the group into one pulse for
uploading. This speeds up AWG load time but may break complex pulses.

Other controls can be: 'multi', 'grp', 'seq'. See below for a description of weird controls.

One a pulsegroup is defined, it is saved, much in the same way a pulse is saved by plsreg. A new group is created
using

`plsdefgroup(pg),`

where pg is a struct with all of the elds above. This will simply save the metadata of the pulsegroup. It knows
nothing about the AWG. If at any time you want to change something in a group (e.g. pg.params, pg.varpar) then
you use

`plsupdate(pg)`

There are some things, for example, the number of pulses in the group (determined by the size of pg.varpar) that
cannot be changed, and plsupdate will throw an error. There is an inherent problem with this approach: A group
is often made in a cell in the pulsedef file. If the cell is changed, the pulsegroup is usually forgotten about. This
has lead to unneeded proliferation of pulsegroups.

# Adding pulses to the AWG 

Let's look at the fields in awgdata:

**chans:** a list of channels that the AWG has. e.g. [1 2 3 4]

**scale:** the full amplitude (in mV) for each channel.

**offset:** an offset (in mV) applied to each channel

**bits:** the resolution of the AWG

**quiet:** a flag used to suppress unnecessary output to the command line during waveform uploading.

**slave:** usually empty. This will signify whether two AWGs are tethered together.

**alternates:** a struct of other awgdatas that can be swapped in and out. For example, the alternate might hold
the awgdata with an awg5k and an awg7k tied together.

**clk:** usually 1e9. The clock frequency.

**waveforms:** a cell array of the names of the waveforms that are in memory. There are a lot because they are
different for every channel, but only the names are stored here.

**pulsegroups:** a struct array of the pulsegroups that are in memory with lots of nice metadata.

**zeropls:** a list of all of the lengths of all of the different pulses. This is used to fill empty channels with zeros (if, e.g. you only want to pulse 2 of the 4 channels) in order to save memory.

In order to understand how we add pulses to the AWG, one must understand the internals of the 5014C. Much of the
software has been designed around it. It is a good idea to read through the programming manual.

The AWG has two kinds of memory. waveform memory: memory used to store voltage values to output sequence
memory: memory used to store information about sequences of pulses- in what order should the pulses be executed.
The software will take care of both of these, but it's a good idea to understand how they work in case you want to
change things:

Generically, we add pulses to the awg using

`awgadd('name_of_some_group').`

This will check if the group is in memory, and if not, it will make it, add the voltages to the waveform memory, and add information to the sequence memory. This will also store meta data about the pulsegroup in awgdata.pulsegroups. awgadd also works on cell arrays of names.

to remove a pulsegroup from the SEQUENCE memory use:

`awgrm('some_name')`, or `awgrm(number)`,

where number refers to awgdata.pulsegroups(number). One should note that when removing by number (e.g.
awgrm(12)), the software will remove everything from pulsegroup 12 and after, and then readd the necessary
groups. This is why a much better idea would be to use

`awgrm(12,'after')`

which will not add back the groups after 12, or to use

`awgrm('all')`

which will remove all groups from memory. Note, that awgrm will NOT remove things from waveform memory.
This makes operations like

`awgrm('the_last_group'); awgadd('the_last_group');`

very fast since the actual waveforms are not manipulated.
To manipulate waveform memory we use awgclear. Common uses are:

`awgclear('unused');`

which will clear the unused groups

`awgclear('all');`

which will clear all waveforms

`awgclear('pack');`

which will check which groups are unused or stale and read them.

`awgclear('pack','paranoid');`

which will remove all waveforms and add them back. Check for no ways to speed up the process.

Other useful awgcommands: 

awggroups; print the awggroups that are in memory with some meta data 

atplschk(grps, inds, opts); a nice graphical way to check pulses