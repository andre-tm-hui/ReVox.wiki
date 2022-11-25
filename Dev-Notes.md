# Adding Voice Changer Effects:
## Files involved:
* interface/fxmanager.cpp
* interface/fxmanager.h
* audiofx/iaudiofx.h
* *Your own DSP library*

## Instructions:
1. Subclass *IAudioFX*, and reimplement all the virtual functions.
> * Process(float *buf) - should call the processing function of your own DSP library. Applies the effect in place.
> * Get(std::string item) - returns the float value of the parameter indicated by *item*. This function should map strings to different *Get* functions of your library.
> * Set(std::string item, int val) - sets the value of the parameter indicated by *item*, to *val*. This function should map strings to different *Set* functions of your library, and pre-process the values to be compatible with your library.
> * GetEnabled() - should call a function in your own library, to check if the effect is enabled.
> * SetEnabled(bool enabled) - should call a function in your own library, to set whether the effect is enabled.
2. Set up *paramMap* to contain all parameters you want to be exposed to the front end, as well as their corresponding widgets.
3. Include your new class in fxmanager.h
4. Add a new instance of your class starting at line 5 of fxmanager.cpp. Note that the order at which effects are added does matter, as effects are applied in the order in which they're added to the *fxs* map.
> Use the following example: *fxs.insert({"_effectNameHere_", std::unique_ptr<IAudioFX>(new _ClassNameHere_(_argumentsHere_))});*
5. Update the *defaultObj* json object to include your new effect and parameters.

### Widgets:
Currently 2 widgets are available. If more specific widgets are needed, let me know.
1. "FXDial" - requires a *min* and *max* argument - a discrete dial, good for settings parameters that lie in a range
2. "FXKeyPicker" - requires no extra arguments - a 12-key keyboard, with each key representing a bit (least significant is C, most significant is B), useful when the effect relies on note selection.

### *paramType* Struct:
* *type* - the widget type
* *unit* - the unit of the parameter
* *toolTip* - a description of what the parameter does
* *min* - an integer representing the minimum value this parameter can take
* *max* - an integer representing the maximum value this parameter can take

## Notes:
* We set parameter values using integers because it makes more sense for the front end, where all widgets use discrete values. This keeps the front end simple, and makes sure devs don't need to worry about the front end when adding new effects.
* All names (effect name, parameter names) are case sensitive, and used when generating the front end UI component.

***
# UI Testing:
## Basic Functionality:
* Add Bind
  * With 0/1+ items in list

## Soundboard:
