This is a step-by-step guide about how to implement a new treatment machine and perform TOPAS simulations with the new treatment machine. In dicom-interface, there are two ways to implement the machine specific beam models:
- using external file, called `machine description file` (no programming required).
- direct implementation of a user defined `treatment_machine` class. (C++ proramming required).

Both approaches have pros and cons, for example, although the direct implementation requires C++ programming knowledge and understand of the concepts used in this library, you can implement versatile details about your system. We recommend to start with `machine description file` and consider the direct implementation if there are details that the `machine description file` cannot cover enough.

We will explain these two approahces in this page.

**Example treatment machine**

Here is the information for the system we will create:
- Institute name: RBE
- Treatment machine name: 1.1
- beam delivery technique: MODULATED (spot-scanning)
- A DICOM-RT Ion file to be simulated: rti_rbe_plan.dcm 

### Method 1. Using machine description file
-----
see the file: **rti/treatment_machines/pbs/rbe_1p1.table**

```json
[geometry]
# key value1 value2
SAD(mm)          1800  2000
rangeshifter(mm) 300 300
#rangeshifter(mm) 80  0 #circle
#rangeshifter_wet 1.15
aperture(mm) 400 400
#aperture(mm) 70 0 #circle

[rangeshifter_thickness]
"30mm" 30
"40mm" 40
"50mm" 50
"60mm" 60
"70mm" 70
"80mm" 80

[spot]
# Nominal Energy (MeV), Energy(MeV), Energy Spread (MeV), ratio, xp (rad), yp (rad), x (cm), y (cm)
60.0     60.0  0.0    1.0    0.0    0.0   0.0    0.0    
250.0   250.0  0.0    1.0    0.0    0.0   0.0    0.0 

[time]
# key value
E(sec) 2
I(nA)  2
dT_up(ms) 3
dT_down(ms) 3
set_x(ms) 0.005
set_y(ms) 0.005
velocity_x(m/sec) 30
velocity_y(m/sec) 3
```

The file consists of sections and key-value pairs in each section. Currently keys are hard-coded so you cannot change except for `[rangeshifter_thickness]`. `#` character is reserved for comment. 

We support four-sections, such as `[geometry]`, `[rangeshifter_thickness]`, `[spot]`, and `[time]`.

##### [geometry]
- ```SAD(mm) sad_x sad_y```: source to axis distance for x and y axis, respectively
- ```rangeshifter(mm) val1 val2``` : cross-sectional dimension of range shifter, if `val2` is `0`, range shifter is considered as cylinder. For non zero `val2`, a box rangeshifter is created.
- ```rangeshifter_wet val```: Unlike TPS, MC tracks particles through physical rangeshifters mostly. If the range-shifter's thickness is given in water equivalent in your DICOM RT-Ion, the `val` will be used to calculate the physical thickness. 
- ```aperture(mm) val1 val2``` : cross-sectional dimension of aperture, if `val2` is `0`, aperture is considered as cylinder. For non zero `val2`, a box type aperture is created.

##### [rangeshifter-thickness]
This section can be omiited if your DICOM-RT Ion gives the thickness value in water equivalent value (300A,0366). However, depending on TPS and institute, the RangeShifter ID is often used to imply the thickness. This section describes how to convert range-shifter ID to physical thickness in mm. 
- ```"key"  val``` : ```"key"``` is rangeshifter ID and `val` is its thickness.

##### [spot]
This specifies the conversion rule from `Nominal Beam Energy` (300A,0114) to the specification of beamlet distribution functions, e.g., mean and std of a spatial distribution, momentum direction distribution, and MU or NP to number of histories to be simulated. 
- ```key``` : `Nominal Beam Energy` in a control point.
- ```val1 val2``` : mean and std of energy distribution, respectively.
- ```val3``` :  conversion ratio of number of histories to be simulated per MU or NP.
- ```val4 val4``` : std of direction cosine of X-Y
- ```val5 val6``` : std of spatial distribution at isocenter. If ```val4``` and ```val5``` are ommited, FWHM/2.355 will be taken for this distribution.

##### [time]
Parameters to calculate time-structure of beam on/off.
- ```E(sec) val```  : Time required for energy changing
- ```I(nA) val```   : Constant beam current. beam-on time is calculated NP/```val``` or MU/```val```
- ```dT_up(ms) val```    : pulse latency to on 
- ```dT_down(ms) val```  : pulse latency to off
- ```set_x(ms) val```    : pulse settling time in x 
- ```set_y(ms) val```    : pulse settling time in y
- ```velocity_x(m/sec) val``` : scan speed along x axis
- ```velocity_y(m/sec) val``` : scan speed along y axis

Thus, Beam on time is ```MU/I(nA)``` or ```NP/I(nA)```. Beam off time is the sum of energy changing, latency (on-off), spot settling time, and spot moving time. However, when energy is changed, the latency, settling time, and moving time will be included in energy changing time.

To test your machine description file with command line tool, see below chapter 3.

### Method 2: Direct implementation
----- 

For direct class implementation, one file (rbe_1p1.hpp) needs to be created to describe the treatment machine and one existing file (treatment_session.hpp) needs to be edited.

####2.1 create a machine specific class
Create a new treatment machine file, `rbe_1p1.hpp` and put somewhere (see below) in your system.

```bash
$ cd /<your_sw_path>/rti.git/rti/treatment_machine/rbe/ 
$ vi rbe_1p1.hpp
```
> note: complete file is in /<your_sw_path>/rti.git/rti/treatment_machine/rbe/rbe_1p1_complete.hpp

The new treatment machine ``rbe_1p1`` inherits ``rti_treatment_machine_ion`` and implements site-specific information handling in overriding methods, such as, ``characterize_history``, ``characterize_beamlet``, ``characterize_rangeshifter``, and ``characterize_aperture``. For the more detail explanation with the code, see below.

Define a class as following:
```C++
#include <rti/base/rti_treatment_machine_ion.hpp>

template <typename T>
class rbe_1p1 : public treatment_machine_ion<T> 
```

And you need to implement the following methods:
- ``rbe_1p1`` : in this default constructor, you can define SAD.
    ```C++
    rbe_1p1()
    {
        treatment_machine_ion<T>::SAD_[0] = 1800.0; 
        treatment_machine_ion<T>::SAD_[1] = 2000.0;
    }
    ```
- ``characterize_history`` is a method where you put the conversion rule from the spot's meterset (MU or NP) to number of histories to be simulated. ``scale`` is a factor for particles per history. This factor is important because the real number of protons to be simulated is too high to complete in a reasonable amount of time. This example assumed that the meterset is the number of particles (NP).
  ```C++
    virtual size_t
    characterize_history(
        const rti::beam_module_ion::spot& s, 
        float scale)
    {
        return s.meterset / scale;
    }
  ```

- ``characterize_beamlet`` is a method to convert spot properties to a PDF distribution (in RTI, we call it `beamlet`) for energy and phase-space variables. For detailed information on these distribution functions, see [Beam source->Distributions](Beamsource) 
  
    ```C++
    virtual
    rti::beamlet<T>
    characterize_beamlet(const rti::beam_module_ion::spot& s)
    {

        // 1. energy distribution 
        // constant energy
        auto energy = new rti::const_1d<T>({s.e},{0});

	    // 2. X-Y position at z
        // DIR vector at beam(x,y,z)
        rti::vec3<T> iso(s.x, s.y, 0);
        rti::vec3<T> beam = this->beam_starting_position(iso,rti::treatment_machine_ion<T>::source_to_isocenter_mm_);
        rti::vec3<T> dir = iso - beam;
        dir.normalize(); 
        
        // 3. Complete fluence distribution
        // this samples x, x', y, y', z, z'
        std::array<T,6> spot_mean = {beam.x, beam.y, beam.z, dir.x, dir.y, dir.z};
        std::array<T,6> spot_sigm = {s.fwhm_x/T(2.355), s.fwhm_y/T(2.355), 0.0, 0.0, 0.0, 0.0};
        std::array<T,2> corr      = {0.0, 0.0};
        auto fluence= new rti::phsp_6d<T>(spot_mean, spot_sigm, corr);

        return rti::beamlet<T>(energy, fluence);
    }
    ```

- ``characterize_rangeshifter`` is a method to configure a rangeshifter from DICOM information. This was very difficult to generalize the conversion from DICOM information to a rangeshifter's dimension, shape, and a position because some hospitals imply the thickness in range shifter's ID, which is string, e.g., "RS 10mm" or "RS10" instead of using the thickness in WET DICOM tag. In addition, the rangeshifter's positions can be defined by offset from snout position instead of tray distance DICOM tag. So this method offers users to configure a rangeshifter based on their DICOM specification.
    ```C++
    rti::rangeshifter*
    characterize_rangeshifter(
        const rti::dataset* ds,
        rti::modality_type m)
    {
        //0. Get a Rangeshifter sequence for given modality.
        auto seq_tags = &rti::seqtags_per_modality.at(m);

        //1. Get a rangeshifter dataset from a rangeshifter sequence.
        auto  rs_ds = (*ds)( seq_tags->at("rs")) ; 
        assert(rs_ds.size() >=1);

        //2. Snout position from control point 0 of ControlPointSequence 0,
        std::vector<float> ftmp;
        auto layer0    = (*ds)(seq_tags->at("ctrl"))[0]; //layer0 for snout position
        layer0->get_values( "SnoutPosition", ftmp);
        
        rti::vec3<float>    lxyz(300.0, 300.0, 0.0) ;  //x-y sizes
        rti::vec3<float>    pxyz(0.0, 0.0, ftmp[0]) ;  //position
        rti::mat3x3<float>  rxyz(0.0, 0.0, 0.0) ;      //rotation

        //3. check RangeshifterID to detiner shifter thickness.
        for(auto r : rs_ds){
            std::vector<std::string> rs_id(0);
            r->get_values("RangeShifterID" , rs_id);
            
	        if ( !rs_id[0].compare("RS10")){
                lxyz.z += 10.0;
            }else if ( !rs_id[0].compare("RS20")){
                lxyz.z += 20.0;
            }
            assert(lxyz.z>0);
        }

        pxyz.z -= lxyz.z ;
        std::cout<<"Range shifter thickness: " << lxyz.z 
        << " (mm) and position: " << pxyz.z <<" (mm)" << std::endl;

        return new rti::rangeshifter(lxyz, pxyz, rxyz);
        
    }
    ```

- ``characterize_aperture`` is a method to configure an aperture from DICOM information. In this method, users can configure site-specific aperture. Multiple-holes aperture is supported.
    ```C++
    rti::aperture*
    characterize_aperture(
        const rti::dataset* ds,
        rti::modality_type m
    ){
        //1. aperture opening points. xypts is a vector of holes.
        auto xypts = this->characterize_aperture_opening(ds,m);

        //2. get a block sequence from a given modality
        auto seq_tags = &rti::seqtags_per_modality.at(m);
        auto  blk_ds = (*ds)( seq_tags->at("blk")) ; 
        assert(blk_ds.size() >=1);

        std::vector<float> ftmp;

        blk_ds[0]->get_values( "BlockThickness", ftmp); //thickness was given
        rti::vec3<float> lxyz(400.0, 400.0, ftmp[0]);   //x-y sizes are not given from DICOM. so nominal values are used.

        blk_ds[0]->get_values("IsocenterToBlockTrayDistance", ftmp); //distance from the isocenter
        rti::vec3<float> pxyz(0.0, 0.0, ftmp[0]);

        rti::mat3x3<float> rxyz(0.0, 0.0, 0.0);

        return new rti::aperture(xypts, lxyz, pxyz, rxyz);
    }
    ```

#### 2.1 register in treatment_session
-----

This is a step to register a new treatment machine `rbe_1p1` in `treatment_session`, especially in `create_machine`.
So when a RTIP or RTIBTR dicom has its machine name as "RBE" and treatment machine name as "1.1", `treatement_session` instantiates `rbe_1p1` and calls `rbe_1p1.create_beamline` and `rbe_1p1.create_source` upon requests from MC engine. 

See below 

```C++
#include <rti/treatment_machine/rbe/rbe_1p1.hpp>

bool
create_machine(
    std::string machine_name, 
    std::string mc_code)
{

    if( !machine_name.compare("rbe:1.1")){ //lower cases only.
        tx_machine_ = new rti::rbe::rbe_1p1<T>;
        return true;
    }
    return false;   
}    
```

### 3. Test with command line tool
----- 
The aim of this step is to check your treatment_machine, "RBE" is working in `RTI` context.

Compile your treatment machine with test/session/treatment_session.cpp. 
```bash
$ cd /<your_sw_path>/rti.git/test/session/
$ cmake .
```

If you run with your plan, you will see the histories generated by RTI interface.
`--pph -1` option means that all beamlets produces only one history regardless of its conversion rule.
This option is useful to do a quick check whether your implementation works.

```bash
$  ./treatment_session --rti ../../treatment_machines/rbe/rtip_demo.dcm --bnumber 1 --pph -1 --output hist.txt
```
If everything works good, you are ready to run TOPAS simulations with your new treatment machine.

or 
```bash
$  ./treatment_session --rti ../../treatment_machines/rbe/rtip_demo.dcm --bnumber 1 --pph -1 --machine pbs:../../treatment_machines/pbs/rbe_1p1.table --output hist.txt
```

#### Test machine descrption file

#### Test direct class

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
$ cd /your_sw_path/rti/example/topas/
$ topas rti_beam_view.txt
```

You will see a picture like

<img src="pics/result_beam_view.png">
