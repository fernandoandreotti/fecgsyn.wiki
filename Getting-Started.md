# Downloading
The latest stable version of the source code for MATLAB/Octave is available in [compressed format here](https://github.com/fernandoandreotti/fecgsyn/releases/download/v1.0/fecgsyn-master.zip). 

If you have git installed and would rather have the latest stable _FECGSYN_, you may consider cloning branch master from GitHub.
 
`git clone https://github.com/fernandoandreotti/fecgsyn.git`

# Installing

Simply extract the compressed package or include your git folder to Matlab/Octave's path.

Matlab users can download and install the toolbox using the following code lines:
```matlab
    cd('<desired_folder>')
    fecgsyn_url='https://github.com/fernandoandreotti/fecgsyn/releases/download/v1.0/fecgsyn-master.zip';
    urlwrite(fecgsyn_url,'fecgsyn_toolbox.zip');
    unzip('fecgsyn_toolbox.zip');
    cd fecgsyn_toolbox
    addpath(pwd);savepath
```
