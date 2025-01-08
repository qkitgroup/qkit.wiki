If your configuration of qkit sets the `user_instrument_dir` qkit-cfg option, you can place instrument drivers in that directory and load them in your notebooks. The [Default Configuration](https://github.com/qkitgroup/qkit/blob/master/src/qkit/install/qkit_local_config.py-tpl) currently sets it to a `instruments` folder next to your current notebook. Please add the file to mainline qkit for distribution when you're done.

A basic device driver looks like this:
```python
from qkit.core.instrument_base import Instrument

class testinstrument(Instrument):

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        pass
```
It extends `Instrument` and must call its super-constructor.

In order to add a property, write a function called something like `do_set_

# Devices
* VNA