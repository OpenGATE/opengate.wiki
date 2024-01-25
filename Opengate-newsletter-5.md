### News

The opengate 10 development is continuing, again with "consolidation" steps. It is not very sexy and does not come with a lot of new features but, hopefully, it will lead to a better and more solid code. The current beta version is now 10Beta7 (`pip install --upgrade --pre opengate`). Here are some recent changes:

- DICOM RT Plan tests: radiotherapy VMAT treatment plan from DICOM RT-Plan file can now be read and generate a complete dose distribution in a patient. This is still a preliminary version and first serves as a test. Kudos to Maxime! 
- Optical physics: the development continues with now material properties integration. 
- Dynamic parametrisation: a new way to manage changes during the courses of a simulation, such as volume movement or source modification, is in the way. Expect fun experiments in the following months!

### The Phase-Space actor

This "old chap" actor, designed almost 15 years ago has been ported to Gate10. The main structure is still the same: providing a volume (it could be a plane, a box or any regular shape), this scorer stores information about every "particle first step" occurring in the volume. The output is stored in a conventional root file with one single tree named "PhaseSpace" and several branches according to the user's choice. What is new in Gate10 is the possibility to select the information that will be stored as branches, e.g. the energy, the position, the time etc. The names of the possible information follow Geant4 names. The full list can be seen in the [documentation](https://opengate-python.readthedocs.io/en/latest/user_guide.html#phasespaceactor), or the [source code](https://github.com/OpenGATE/opengate/blob/master/core/opengate_core/opengate_lib/digitizer/GateDigiAttributeList.cpp). 



```python
```




***
Remember the Hackathon in Feb 2024: https://indico.in2p3.fr/event/30972/overview
Next Opengate scientific meeting: May 2024 (to be announced)

As always, your feedback is crucial to us. Please don't hesitate to reach out with any questions, suggestions, or comments.  
Thank you for your continued support and contributions. 

Happy Christmas to all!

2023/12/22

