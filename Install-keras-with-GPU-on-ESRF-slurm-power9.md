I found very useful instructions to run tensorflow at the ESRF/slurm/power9 here: 

https://confluence.esrf.fr/pages/viewpage.action?pageId=17872926

However, there is a problem when trying to install a new environment: the installation of tensorflow (using silx wheels) fails when installing a dependency [grpcio].

I managed to get a working version by doing: 

First, create a miniconda installation for ppc64le and python 3.8 (I used the file ```Miniconda3-py38_4.12.0-Linux-ppc64le.sh```). Activate it and do:

```
pip install --upgrade pip setuptools
pip install --trusted-host --find-links=http://www.silx.org/pub/wheelhouse http://www.silx.org/pub/wheelhouse/tensorflow-2.2.0-cp38-cp38-linux_ppc64le.whl
```

Note that for this version of tensorflow, there is no need to install ```keras``` as it is already available in ```tensorflow.keras```. However, if ```keras``` has to be installed, use the fixed version ```pip install keras==2.4``` to avoid an import error.


To use GPUs you always must define: 
```
export LD_LIBRARY_PATH=/scisoft/cudnn-10.1-linux-ppc64le-v7.6.5.32/lib:$LD_LIBRARY_PATH  # This is required to access cuDNN otherwise GPUs are not available
``` 

To test GPUs are used, open python and enter:
```
import tensorflow as tf
print("Num GPUs Available: ", len(tf.config.experimental.list_physical_devices('GPU')))
``` 
(obviously, the result must be >0).

As an example, you can run (in the ```examples_keras``` directory)(https://github.com/rafaelcelestre/mlcrl/blob/main/examples_keras/handwriting_digits_chollet.py)
```
python handwriting_digits_chollet.py
```






