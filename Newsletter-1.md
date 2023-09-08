Dear all,  
  
We wanted to provide you with an update on the progress of Gate10. While Gate 9.3 continues to serve your needs, we have been hard at work shaping the future with Gate10. Although we don't have a fixed release date yet, we're steadily moving forward through successive beta versions, with the current one being 10.0beta03. This beta version is already quite usable, with our team using it extensively, but please be aware that some API changes may still occur.  
  
Here are some highlights of what's happening with Gate10:  
  
- **Windows Version:** in addition to Linux and MacOS, a Windows version is now available. Warning: it's incomplete yet and lacks features like multithreading, QT visualization, and sub-process capabilities.  
- **Parallel worlds**: see belox
- **New PHSP source type:** phase space can now be used as phase space
- **Enhanced IEC NEMA phantom description:** the IEC NEMA 6 spheres phantom description for SPECT or PET simulations is available 
- **Spawn Process Management:** Gate10 can be embedded in notebooks or custom applications. We will focus on explaining this feature in a future newsletter.
- **TPS Source:** support for Treatment Planning for Proton (TPS) sources  
- **VRML Visualization:** alternative to QT visualisation  
- **PET/SPECT digitizer modules:** Hits, Singles, Blurring, Efficiency, Windowing, and Spectral Projection.  
- **Production Cuts Management:** production cuts are now managed with G4 regions,

**Focus on "Parallel Worlds"**

Gate10 introduces the Geant4 feature known as [parallel worlds](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Detector/parallelWorld.html), allowing you to create isolated copies of detector geometries and particle tracks within your simulations. This capability enables you to model different experimental conditions or scenarios simultaneously without interference. For instance, this can be interesting for SPECT imaging when voxelized volumes intersect detectors. Detectors and voxelized volumes can exist in two separate "worlds," with particles in the intersection considered only in the detector. You can explore this feature with our test example in [test057](https://github.com/OpenGATE/opengate/blob/master/opengate/tests/src/test054_parallel_geometry.py)).  
  
As always, your feedback is crucial to us. Please don't hesitate to reach out with any questions, suggestions, or comments.  
Thank you for your continued support and contributions.

2023/09/08