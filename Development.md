# Developing
To get the latest (but possibly unstable) code, clone PyFFI from its [Git repository](http://github.com/niftools/pyffi):
```bash
    git clone --recursive git://github.com/niftools/pyffi.git
    virtualenv -p python3 venv
    source venv/bin/activate
    pip install -r requirements-dev.txt
```
Be sure to use the --recursive flag to ensure that you also get all of the submodules.

If you wish to code on PyFFI and send your contributions back upstream, get a [github account](https://github.com/signup/free) and [fork PyFFI](http://help.github.com/fork-a-repo/).

## Testing
We love tests, they help guarantee that things keep working they way they should. You can run them yourself with the following:
```bash
    source venv/bin/activate
    nosetest -v test
```
or:
```bash
    source venv/bin/activate
    py.test -v tests
```
## Documentation
All our documentation is written in ReST and can be generated into HTML, LaTeX, PDF and more thanks to Sphinx. You can generate it yourself::
```bash
    source venv/bin/activate
    cd docs-sphinx
    make html
```
## Examples
* The [Blender NIF Plugin](https://github.com/niftools/blender_nif_plugin)
* QSkope PyFFI's general purpose file editor.
* The niftoaster (PyFFI's "swiss army knife") can for instance
  [optimize NIF files](http://cs.elderscrolls.com/index.php?title=Nif_Optimization>), and much more.

## Todo
- [ ] Write dedicated utilities to optimize particular games (start
     with Oblivion, maybe eventually also do Fallout 3, Morrowind,
     etc.).
- [ ] Aion caf format (MtlNameChunk header?).
- Refactoring Plans:
    - [ ] What's up with get_global_child_names?
    - [ ] Common base classes for pyffi.object_models.xml.basic.BasicBase/StructBase and pyffi.object_models.xsd.SimpleType/ComplexType (e.g. pyffi.ObjectModel.SimpleType/ComplexType)
    - [ ] Derive object_models.array_type and object_models.StructType from common subclass pyffi.object_models.ComplexType, use these then as base classes for object_models.xml.array and object_models.xml.struct\_.StructBase
    - [ ] Use pyffi.utils.graph for all object_models.XXX implementations
    - [ ] Upgrade QSkope and XML model to use GlobalNode instead of the current ad hoc system with Refs
    - [ ] Improve the abstract object_models.Delegate classes (i.e. naming, true abstract base classes, defining a common interface); also perhaps think about deriving these delegate classes from TreeLeaf (only leafs have editors!)?
    - [ ] Ditch version and user_version from the object_models interface, and instead use object_models.Data as a global root element that contains all file information with a minimal format independent interface; implementation plan (this is already partially implemented, namely in the nif format):
    - [ ] Use abstract Data and Tree base classes fo the XSD parser, in subsequent 2.x.x releases
    - [ ] Update the XML parser to follow the same scheme, when switching from 2.x.x to 3.0.0, and document the 2.x.x -> 3.0.0 migration strategy
    - [ ] Deprecate the old methods (XxxFormat.read, XxxFormat.write, XxxFormat.getVersion, and so on) in 3.x.x
    - [ ] Remove old method in 4.x.x
    - [ ] One of the aims is that qskope no longer relies on any object_models.xml/object_models.xsd specific implementations; if it only relies on the abstract base classes in object_models.Graph and object_models.Data then future expansions are a lot easier to cope with; in particular, qskope should never have to import from object_models.XXX, or Formats.XXX
- [ ] Doctests for all spells.
- Improve overall documentation, for instance:
    - [ ] Add docstrings for all spells
    - [ ] Add docstrings for all spell methods
- [ ] Move all regression tests to the tests directory (but keep useful examples in the docstrings!)
- [ ] Add spell support for qskope directly using the pyffi.spells module
- [ ] Allow qskope to create new spells, from a user supplied spells module
- custom spell module creation wizard (creates dir structure for user and stores it into the configuration)
- [ ] Custom spell creation wizard (adds new spell to user's spell module)
- [ ] Automatic templates for typical spells
- PEP8 Conventions:
    - [ ] Resolve all complaints from cheesecake's pep8 checker

