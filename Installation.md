## Requirements

To run PyFFI's graphical file editor QSkope, you need 
[PyQt4](http://www.riverbankcomputing.co.uk/software/pyqt/download>).

## Using the Windows installer

Simply download and run the Windows installer provided in our [Releases](https://github.com/niftools/pyffi/releases>).

## Manual installation

If you install PyFFI manually, and you already have an older version
of PyFFI installed, then you **must** uninstall 
the old version before installing the new one.

### Installing via setuptools

If you have [setuptools](http://peak.telecommunity.com/DevCenter/setuptools)
installed, simply run:
```bash
  easy_install -U PyFFI
```
at the command prompt.

### Installing from source package

First, get the [source package](https://github.com/niftools/pyffi/releases>).
Untar or unzip the source package via either:
```bash
  tar xfvz PyFFI-x.x.x.tar.gz
```
or::
```bash
  unzip PyFFI-x.x.x.zip 
```
Change to the PyFFI directory and run the setup script:
```bash
  cd PyFFI-x.x.x
  python setup.py install
```

## Uninstall

You can uninstall PyFFI manually simply by deleting the `pyffi`
folder from your Python's `site-packages` folder, which is typically
at:
```
  C:\Python25\Lib\site-packages\pyffi
```
or:
```
  /usr/lib/python2.5/site-packages/pyffi
```