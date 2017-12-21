Welcome to the monoensemble wiki!

# Common problems
1. Problem: Error message on Windows: `ImportError: numpy.core.multiarray failed to import`
Reason: old version of numpy, potentially without MKL extensions. You need to install a version of numpy with MKL extensions, get the wheel from here: https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy, and install with:
`pip install --upgrade --force-reinstall <path to wheel file>`
