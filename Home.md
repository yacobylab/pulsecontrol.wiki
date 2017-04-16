# Introduction 

Idea: we want a way to have a high level language to create complex experiments with ease, while still being 
exible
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