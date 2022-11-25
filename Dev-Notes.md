### Adding Voice Changer Effects:
## Files involved:
* /interface/fxmanager.cpp
* /interface/fxmanager.h
* /audiofx/iaudiofx.h
## Instructions:
1. Subclass *IAudioFX*, and reimplement all the virtual functions.
> Process(float *buf) - 

virtual void Process(float *buf) {}
    virtual void Reset() {}
    virtual float Get(std::string item) { return 0; }
    virtual void Set(std::string item, int val) {}
    virtual bool GetEnabled() { return false; }
    virtual void SetEnabled(bool enabled) {}