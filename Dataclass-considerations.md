# Background: 
We need a generic "CombinedData" dataclass to carry the various pieces of data belonging to a measurement. 
The modular processing steps (defined in the "ProcessingStep" dataclass) would operate on this data. 
The individual data arrays (defined in "BaseData") are based on XArray DataArrays, to which we add extra pieces of information. 
For Data I/O operations, we are considering leveraging the Tiled package from BlueSky.

# Requirements for CombinedData
The requirements for the CombinedData dataclass are: 
 - **Repeatable:** We keep track of which processing steps were applied to the data (in the provenance log), and we should be able to redo this process with that information
 - **Graph support:** The data should support converging and diverging branching steps without losing track of its provenance (see example graph)
 - **Flexibility:** If we want these modular data corrections to work for a wide range of X-ray and neutron data, we should be able to dynamically add datasets (and perhaps inherit grouped propertymethods). 

# Requirements for ProcessingStep
The ProcessingStep instance should have all necessary information to apply a process to one or multiple data arrays in the CombinedData class. Requirements include: 
  - **Storing produced values:** During this process, values or arrays may be calculated (e.g. detector efficiency maps) which can be stored or cached for later use without having to recalculate them. 
  - **Applicability check:** The ProcessingStep should have the ability to check whether it *can* be applied to a certain CombinedData, i.e. whether all required information is present and of the right shape. 
  - **Literature references?** Optionally, a literature reference might need to be added (maybe to the notes) to show where a correction is documented. 

# Requirements for BaseData
BaseData is where a single element of data lives. 
The requirements for this are quite lengthy: 
  - **Performant arrays:** We need a performant array that is well-supported yet with a low barrier of entry. We suggest using XArray for this with Dask (natively supported by XArray). 
  - **Uncertainties:** We want to be able to track associated uncertainties, optionally multiple uncertainties, thus these come as a list. 
  - **Scaling factor with scaling uncertainties:** Some processing steps are simple scaling operations. For those, we will apply the processing step to the scaling factor instead of to the data array for speed. This scaling factor can be applied to the array in a subsequent processing step (also normalizing the scaling uncertainties)
  - **Rank of data:** A note needs to be made of the rank of the data, so we can separate data dimensions from other dimensions (motion, temperature, etc). 
  - **Units:** We need to keep track of the units used upon ingestion, which are then converted to internal units (that are unified for the entire modular data corrections package). Finally, we want to display the data in the units the user desires. 
  - **Data source:** Each data array needs to carry its own data source information, as data in the CombinedData class might originate from multiple sources (Masks, for example). Not sure what this would look like when multiple data sources are underpinning a data array (for example intensity of one source, which has been subtracted with data from another)

# Open questions
  - Q: How can we ensure reprocessing of data is possible?
  - Q: Consider leveraging Tiled for data I/O. That might offload a lot of data I/O to SEP (Somebody Else’s Problem). 
  - Q: What design decisions would make graph-visualisation work easier later on (step_id with Dewey decimal system?). Nested list of steps?
  - Q: How to do frame caching cleverly? (e.g. preprocessed backgrounds, detector efficiency)
  - Q: Do we need to specify data dimensions, associated axes, etc. in the expanded manner like NeXus does, or is it sufficient to indicate data dimensions/rank

# Example dataclass design: 

![image](https://github.com/user-attachments/assets/bbb24806-9c78-47fe-a1c9-a6055a2aaaaf)
