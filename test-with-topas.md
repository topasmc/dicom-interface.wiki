## TOPAS
----- 

### Extension compile
Go to your topas installation directory and compile with extensions.
> note: you don't have to edit TOPAS extension files of RTIon.

```bash
$ cd /<your_topas_path>/
```

Add two lines in CMakeList.txt as following:
```cmake
include_directories (
    ${CMAKE_BINARY_DIR}
    ${CMAKE_BINARY_DIR}/extensions
    ${PROJECT_SOURCE_DIR}/Geant4Headers
    ${PROJECT_SOURCE_DIR}/include
    /<your_sw_path>/rti.git/
    /<your_gdcm_include_path>/gdcm-<version>/
)
```

```bash
$ cmake -DTOPAS_EXTENSIONS_DIR=/<your_sw_path>/rti/topas/rtion .
$ make -j4
```

### Run a TOPAS example

Let's run a simple run with your beam model with TOPAS.
For more information about TOPAS extensions including parameter file, see [TOPAS extensions](Topas-extensions).

```bash
$ cd /your_sw_path/rti/topas/tutorial
$ topas rti_beam_view.txt
```

You will see a picture like

<img src="pics/result_beam_view.png">
