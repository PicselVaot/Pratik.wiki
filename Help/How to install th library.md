# Prerequisites

Pratik "Pratik" is only compatible with python 3.7 and above.

# Installing

You can get the library directly from PyPi

* Unix / macOS

```bash
python3 -m pip install -U Pratik
```

* Windows

```bash
py -m pip install -U Pratik
```

It is sometimes recommended to avoid libraries polluting installations or to use a different version than the one
already installed.  
It is also possible that you do not have the permissions to install libraries on your system.  
To do this, you can use virtual environments.  
There is an in-depth tutorial available on
[Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html)  
But to make it simple you can do this:

* Unix / macOS

```bash
cd your-code-source
python3 -m venv code-env
source code-env/bin/activate
pip install -U Pratik
python3 -m Pratik --version
```

* Windows

```bash
cd your-code-source
py -m venv code-env
code-env\Scripts\activate.bat
pip install -U Pratik
py -m Pratik --version
```  
