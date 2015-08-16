#Example 1

In this example, I tried to put the **minimum information** for simulating Geant4 and taking care of data.

If you want other features such as physical cuts, advanced detector definition, sensitive detector, field, messenger etc., I will try to introduce them in later examples.

###Directories
1. **Ex1**
   - _KUNPLEx1DetectorConstruction_
   - _KUNPLEx1PrimaryGeneratorAction_
1. **Ex1_Action**
   - _KUNPLEx1SteppingAction_
   - _KUNPLEx1TrackingAction_
1. **Ex1_ROOT**
   - _KUNPLEx1ROOTSteppingAction_
   - _KUNPLEx1ROOTTrackingAction_
   - _KUNPLEx1ROOTEventAction_
   - _KUNPLEx1ROOTAna_


###Examples
1. **KUNPLEx1**  
   : This example use only the classes in **Ex1** directory. _G4UserDetectorConstruction_ and _G4UserPrimaryGeneratorAction_ is the very basic two classes for simulation. Geant4 will not work without them. 
1. **KUNPLEx1_Action**  
   : This example use classes in **Ex1** and **Ex1_Action** directory. You can do your simulation with
_G4UserDetectorConstruction_ and _G4UserPrimaryGeneratorAction_, but this doesn't mean that you can touch the simulation result. To actually handle the data, Geant4 needs user actions. The very direct action touching the data is _G4UserSteppingAction_. The _UserSteppingAction(const G4Step* step)_ method of this _G4UserSteppingAction_ is called every step (meaning any interaction between track and medium). Methods in _G4UserTrackingAction_ is called every start and end of track.
1. **KUNPLEx1_ROOT**  
   : This example use classes in **Ex1** and **Ex1_ROOT** directory. If you are going to analyze data with ROOT, you probability want to save data in ROOT file. This example use KUNPLEx1ROOTAna class to satisfy this feature.