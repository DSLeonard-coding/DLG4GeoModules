# DLG4::GeoModules
> Zero-scaffolding Compile-time pluggable geometry modules, with run-time selectable recipes for Geant4.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Overview
GeoModules is designed for frequently modified detector geometries, especially for HPGe where samples and supporters may change frequently.

It now uses no app-side scaffolding, no customization of DetectorConstruction.hh/cc is usually needed.

You only need to use  the provided one for most uses, or inherit from it with a default constructor and destructor, and add content in your own pluggable modules. 

Geometries are modular with runtime recipe selection.   If used as intended with [DLG4::VolumeBuilders](README.md), materials are selected by user defined name or NIST name.

## QuickStart

The quickest way to get started and follow along is by forking the [VBDemo](https://www.github.com/DSLeonard-coding/VBDemo) code that uses DLG4::GeoModules and [DLG4::VolumeBuilders](https://www.github.com/DSLeonard-coding/VolumeBuilders), just rename references to VBDemo in the CMakeLists.txt and review or edit the code there as you follow the overview here.  Most of this is easier to see by example.

## Modules

The system uses compile-time pluggable, runtime selectable .cc and .inc (essentially headers, X-macro headers to be precise) to add materials, modular geometry parts, and "context" variables that connect them.   

### Recipes
At present individual modules are not runtime-selectable, in part because not all define a world volume.  Instead, pre-defined recipes are runtime selectable code.  Most samples will define a short recipe that simply calls the materials module to load, the base detector module, optional supporter modules it needs, and a sample module.  Run-time definable recipes could be added if there's a motivation.  

### Module basics

Every .cc gets a .inc that declares its module name.  
Every .inc can optionally declare a [recipe](#recipes) that can be selected at runtime.

You can define:

- matierals in src/core/MaterialsGeoModules.cc
- Shared geometry variables in src/core/GeoModulesContextVariablesCore.cc
- Colors in src/core/GeoModulesContextVariablesColor.cc
- Geometry modules can go anywwhere uncer src/ that you want.  The module class names must be named as `<ModuleName>GeoModule`,  so it's best to name the .cc files as `<ModuleName>GeoModule.cc` and .inc. 

### GeometryModules

There is no structural difference between module types, ie a geometry module vs any other kind of module.  They are just code, but most are meant to define a geometry element.   They simply define a constructor:
```cpp
MyModuleGeoModule::MyModuleGeoModule()
```

and are available to all modules via the context object:
```cpp
context->ConstructGeoModule("MyModule")
```
with the same name as the base name of the constructor. Normally that construct call will be done in a recipe, but it could also be a conditional call in another module. 

The geometry modules have access to the shared variable names and world pointer through the `context` variable

```
context->your_shared_variable
context->Colors.white  
context->SetWorldVolume(logical_volume_ptr)
context->GetWorldVolume()
```
 
This allows global interface variables for aligning modules to each other, or allows access to global materials stores, etc, without needing to change the constructor parameters in all the modules. In general though any kind of variable or object, with methods, can be shared.


You can also call other modules through
```
context->ConstructGeoModule("SomeModule")
```

Methods are made available via the VolumeBuilders libraries,
particularly through the VBHelpers alias, which presently provides tools for accessing and modifying materials and elements.

### Materials and Elements
#### Local materials
Materials can be defined in any module, such as [MaterialsGeoModule.cc/inc], and are now accessed in other modules via their Geant global material names through VBHelpers::GetMaterial("some_name")

#### NIST materials
Nist materials are also retrieved the same way using the NIST material name, and density can be adjusted as shown below.

#### Examples 

```cpp
VBHelpers::GetMaterial("copper")  # Gets copper material defined in our materials module
VBHelpers::GetMaterial("G4_Cu")  # Gets Nist copper, no need to define it. 
VBHelpers::GetElement("Pb")   # Gets element Pb either defined in our Materials module or from NIST
```
Materials and elements are first searched from the local GEANT store (G4Material::GetMaterial) , ie, from our Materials module, and if not found there then searched in the NistManager, so local names will shadow NIST names.

#### Modifying density and renaming materials (useful for sample_mat)

This helper can copy a material and change its density and name, useful to unify sample names, which means you don't have to change your generator selection for every sample.  A good practice is to always use "sample_mat"

```cpp
auto *sample_mat = VBHelpers::CopyMaterial("copper","sample_mat",density,unit)
```
The first argument can be a G4Material pointer, or can be the string name of a NIST material or a material from our materials module (see below).  


### Builing a new project 

There are a few details to the format of the module file, particularly how they include their own .inc files.

While the library is very modular now, still the best way to use it is just fork (clone, and edit the git origin) the [VBDemo project](https://www.github.com/DSLeonard-coding/VBDemo).  

The provided demo has no physics or tracking/ntuple output included, just geometry, but `demo/src/core/TheSimulation.cc` (and .hh)  is ready to add them and comes with examples commented out for CupSim usage.  The CMakeLists.txt also comes already setup to use your Geant and ROOT installations. See instructions there.

Another project, DLG4ModuSim, is in the works as a skeleton sim based on VBDemo, back-constructed from a multi-detector HPGe simulation.


### Create a module fast and easy using the clion templates
You can copy and .cc and .inc in the demo/src/Geometries directories and just rename things. I'll go over that below.  But easiest is to just open the demo/CMakeLists.txt as a project in Clion (it's already configured for Clion, which has free versions)  and go to 
```
File->New->VBDemo Geometry
```
You will get a box asking for three inputs which you can fill out like this example:

1) MODULE_BASE_NAME     :     TestBox
2) GEORECIPE_NAME       :     TestBox
3) MATERIAL             :     G4_CONCRETE

The material can be one you defined in the materials file or a NIST one like here.  No quotes.

Click ok and you're done.  You can modify the shape to your desire.
This just creates code for a simple one-material starter shape, but you can customize from there.  That part is your job.  The recipe loads materials, a world geometry and your shape.

Choose VBDemo command_line from the build panel on the upper right and click play to compile and run it. (Be sure to read the BuildInstructions first to setup your environment variables.)

Alternatively, select VBDemo gui < demo/input.txt
This takes input from the mentioned file.
By default it this is setup to run the assembly demo.


### Building the world

We'll get to details of modules, but at least one must call
```
context->SetWorldVolume(some_G4VPhysicalVolume_pointer)
```
The default build as a WorldGeoModule included so you just have to modify it and include it in your recipes.

Other modules position parts relative to the shared variables you define in the file described above.
So you can assign values to a vector in your world module and position things based on that in your sample module.

### Recipes and Module Code Example and Details

Here's an example X-header and recipe produced by the present version of the Clion template:
```cpp
//BoxTest GeoModule
//file and template author D.S. Leonard, refactored 2025
//This is an X-header, included in parts

//*********EDIT TO DEFINE A UNIQUE MODULE NAME HERE*****************
//***The class name, for use in the .cc, will be MODULE_BASEGeoModule*****
#define MODULE_BASE BoxTest

#include "GeoModules/GeoModule_Inline1.inl"
#ifdef INCLUDE_GEOMODULE_RECIPES
/////////////Edit the Recipe name and the recipe  ////////////////////////
void CLASSNAME::RegisterRecipes(GeoModulesParserPtr parser) {
    parser->AddRecipe("BoxTest",
        [](GeoModulesContextPtr context) -> void {
            context->ConstructGeoModule("Materials");
            context->ConstructGeoModule("World");
            context->ConstructGeoModule("BoxTest");
    });
}

#endif
#include "GeoModules/GeoModule_Inline2.inl"
```
**These examples can and will change, so best to check the latest demo code.**

The MODULE_BASE defines the base name of the class for your module, which as written because BoxTestGeoModules.  **A recipe** is defined for "BoxTest" (you can name it differently and even add multiple recipes).  It selects a Materials module, the "World" module and the "BoxExample" module that will be provided in the corresponding cc file.  

And here is the cc code for the same:
```
// pre-declared clion template variables.  You can delete these in the generated files.
// BoxTest
// BoxTest
// G4_CONCRETE

// ReSharper disable CppExpressionWithoutSideEffects
//BoxExample GeoModule
#include <GeoModules/GeoModules.hh>
#define INCLUDE_GEOMODULE_RECIPES
#include "BoxTestGeoModule.inc"                                //MUST MATCH MODULE NAME
#undef INCLUDE_GEOMODULE_RECIPES

#include "DetectorConstruction_includes.hh" // common includes
#include <VolumeBuilders.hh>


namespace VB = DLG4::VolumeBuilders; // Geometry builder helpers.

void BoxTestGeoModule::Construct(GeoModulesContextPtr context) {      //MUST MATCH MODULE NAME
    static bool firstcall = true;
    if (!firstcall) {
        // only run once
        return;
    }
    firstcall = false;
    G4cout << "now building BoxTestGeoModule()  ()\n" << G4endl;

    //make a dedicated sample_material for vertex generation.  Can adjust density with optional 3rd parameter
    G4Material *sample_mat = VBHelpers::CopyMaterial("G4_CONCRETE", "sample_mat");
    VB::SetGlobalDefaultUnit(VB::Length::mm); // set a global unit

    auto box_part = VB::CreateZDeltaBoxBuilder(
                    "BoxTest_box", // name
                    10, // x total size
                    10, // y total size
                    -5, //  z start
                    10) //  z change
            ->SetColor(1, 0, 0) // red
            ->SetPhysOffset(context->sample_center)   // use a context variable to position it!!
            ->SetMother(context->GetWorldVolume())
            ->SetMaterial(sample_mat)              // you could also provide a string name here!
            ->ForceSolid(true)
            //->SetPhysOffset({mm, 0, 0, 0})      // No offset needed often for ofset solid
            ->MakePlacement();
}
```

The preamble, up to the Construct() signature, has a mostly required format.  You can add more includes or such of course.  But BoxTest include and Construct call must be defined correctly.  The Clion template does it though.   

This example uses VolumeBuilders to define the geometry.   It has many advantages, but even if you define it traditionally, VB provides helpers to get the material names etc. 

## Building

Depending on the build you're working from, copy either the vb_user_setup_general.sh or DLG4Modusim_setup_general.sh or similar script to your home directory, usually renaming it to remove `_general`, and edit the geant and root paths.  These should point to the top of the install directory for geant, build directory for root, as in the example file. Check the top of your CMakeLists.txt file and make sure the correct one is set under
```
#-----------------------------------------------------------------------------#
#Configure cmake helpers
#-----------------------------------------------------------------------------#
set(SETUP_FILE "vb_user_setup.sh")
```


You do NOT need to source this before running an IDE or such.  The CMakeLists.txt siphons variables from it.  That's (one reason) why it _must_ be in the right place. But you do need to source it to run from the command line. 

From there you can use the Clion instructions above for development.  For building from CLI, for cluster use, etc... the instructions are essentially the same as [for DLG4::VolumeBuilders](HowToBuild.md)  and in fact you can build the demo from either the top VolumeBuilders directory/config or from the demo directory and build config.

From your VBDemo install (also available from VolumeBuilders) do:

```bash
> cmake -B build
> cmake --build build
```
To run the demo, it's best if your geant has OGL and QT support through:
```
   -DGEANT4_USE_QT=ON \
   -DGEANT4_USE_OPENGL_X11=ON
```

The and the demo will be in **build/bin/VBDemo**
(It may also end up in bin/VBDemo or possibly demo/bin/VBDemo, as installation is a little in flux now.)  As well, if building from VBDemo, you can find the VolumeBuilders library will be in **build/VolumeBuilders-build/libVolumeBuilders.a** or possibly a similar location.

### Shared variables and DLG4Units:
You can create any kind of shared variables you want, best declared in **src/core/GeoModulesContextVariablesCore.cc**, but the modern included way is to use [DLG4Units](https://www.github.com//DSLeonard-coding/DLG4Units)  included by VolumeBuilders, and the existing shared variables use this.

The main points are
1) to use Length::mm (In DLG4::VolumeBuilders:: or DLG4::Units::, ie DLG4::VolumeBuilders::Length) instead of CLHEP::mm,
2) Use the Length type instead of G4double, and Length3Vec instead of G4ThreeVector
3) Use my_length.Native to pass raw G4double values to geant.
4) If you need a raw double in units of mm, you can get it with my_length.InUnits(VB::Length::mm)  or any other unit you need. Note DLG4::VolumeBuilders:: is generally aliased to VB:: in most of the code.

Note, most provided examples use this to make a namespace alias
```cpp
#include <VolumeBuilders.hh>
namespace VB = DLG4::VolumeBuilders;
```
so then you can refer to `VB::Length`

These simple changes will prevent bugs from failing to multiply units or multiplying untis twice.  For shared variables this is particularly helpful since context is lost and there is no standard for sharing variables as a double (is it before or after multiplying by units?  which unit?) . It eliminates manual conversion math and provides a clear interface to get values in desired units.

## Advanced Geometry Writing

When you're comfortable with the overal system you can learn more about writing geometries with [DLG4::VolumeBuilders](https://www.github.com/DSLeonard-coding/VolumeBuilders) the provided link.