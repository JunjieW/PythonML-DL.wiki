### How to setup Jupyter in Cygwin (Updated 2016/11/02)
#### 0. Cygwin install packages: 
##### make sure install both binary ****and source, or you will probably get compiling errors.
* python
* python-devel (maybe if you download python source, you won't need this)
* libX11-devel 
* libfreetype-devel 
* pnglib
* (maybe others which were installed with existed packages, you might run into different error message if any missing)


#### 1. In Cygwin, use `pip` to install Jupyter and matplotlib 
* `$ pip install jupyter`
* `$ pip install matplotlib`, if you correctly install/download the required package and most importantly the python source from Cygwin package manager, you will be free with headache. What I encountered is error message "Python.h: no such file or directory" at the last stage of compilation when used pip to install matplotlib. That why I mentioned the necessity of choosing source when installing packages.


#### 2. Start Jupyter notebook server
##### To start the Jupyter notebook server, in Cygwin, type `$ jupyter notebook` or without browser `$ jupyter notebook --no-browser` ([guidance from Jupyter website](http://jupyter.readthedocs.io/en/latest/running.html#id5)), then some info will show with a localhost address from which you can access to the notebook. You will see
```bash
$ jupyter notebook --no-browser
[I 23:59:12.696 NotebookApp] The port 8888 is already in use, trying another port.
[I 23:59:12.788 NotebookApp] Serving notebooks from local directory: /usr/include/python2.7
[I 23:59:12.788 NotebookApp] 0 active kernels
[I 23:59:12.788 NotebookApp] The Jupyter Notebook is running at: http://localhost:8889/
[I 23:59:12.789 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
```
##### Note: if you're not running wiht X11, you will get a warning if you start with the default mode with browser, but it still works.
##### One more thing to mention is that, the current dir you start Jupyter Notebook server will be the startup folder shown on the Notebook web interface, more guidance can be found in the Jupyter Quick Start Guide.


#### 3. Enjoy
##### Then you can now open a browser in windows, and use the address shown. 
##### It's not from Cygwin, but the same thing, if you have X11 running with a browser installed in Cygwin, you can also access the notebook from Cygwin, but for now, I don't want to install a browser in Cygwin and start X11 everytime I want to use the notebook)

----
### TensorFlow 101




