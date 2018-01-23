In the following you find a list of the most essential functions a VNA driver has to support for basic microwave measurements on qubits and resonators.

# Adjustable parameters
* Number of Points:  ‘nop’
* IF Bandwidth:  ‘bandwidth’
* Number of averages:  ‘averages’
* Averages on/off:  ‘Average’
* Center Frequency:  ‘centerfreq’
* CW-Mode on/off:  ’cw’
* CW-Frequency:  ‘cwfreq’
* Start-Frequency:  ‘startfreq’
* Stop-Frequency: ’stopfreq’
* Span: ‘span’
* Power: ‘power’
* Sweepmode, Hold/Sweep:'sweep_mode'
* Electrical Delay:'edel'
* Type of the sweep, linear, log, etc:’sweep_type’
* point by point or sweep by sweep averaging: 'avg_type'

# Nonadjustable Functions
* get frequency Array: 'get_freqpoints'
* get Data: 'get_tracedata'
* Clear Averages:’avg_clear’
* VNA is ready after averaging is completed: 'ready'
* End remote Modus: 'returnToLocal'
