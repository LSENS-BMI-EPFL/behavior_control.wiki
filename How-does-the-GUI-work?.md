# Behaviour GUI

This page describes how the GUI **interface** as well as **figure object**, as defined by `DetectionGUI.m` work in their main ideas.

## User interface overview

In the following image, find a quick overview of the different features of the GUI and what they are for.
Note that in a given experiments, not all GUI sections are parameters are necessarily used.

![](https://github.com/LSENS-BMI-EPFL/behavior_control/blob/abisi-patch-1/docs/AnnotatedGUI.png)

Each of the interactive button, checkboxes and textboxes in the GUI interact in the backend with the logic explained below.

## Behaviour GUI object

The main types of functions in the `DetectionGUI.m` code can be broken down as follows.

1. **Initialization Functions**:
   - `DetectionGUI` initializes the graphical user interface (GUI) when called.
   - `DetectionGUI_OpeningFcn` handles setup when the GUI is first made visible, including setting defaults for session types, directories, and other session parameters.
   - `DetectionGUI_OutputFcn` handles the output to the command line from the GUI.

2. **Session and Parameter Setup Functions**:
   - Functions that configure the session type (e.g., two-photon, three-photon, optogenetics), session behavior, stimulus types (auditory, whisker), and light or reward settings.
   - These settings include checkboxes and dropdown menus for different experiment conditions, such as `TwoPhotonCheckbox`, `LightCheckbox`, etc.
   - Includes timeline and stimulus parameters for each session (e.g., `MinQuietWindowTag`, `ResponseWindowTag`, `ArtifactWindowTag`, etc.).

3. **Event Handling Functions**:
   - Functions that handle changes made by the user, such as input from GUI elements (`MinQuietWindowTag_Callback`, `ResponseWindowTag_Callback`, etc.).
   - These manage changes in experimental settings by reading user input, validating values, and updating parameters accordingly.

4. **Axes and Display Initialization**:
   - Functions that prepare GUI plots and axes, such as `axes(handles.TrialStartTTL)` and others for displaying trial performance, camera output, etc.

5. **Stimulus and Camera Configuration**:
   - These functions manage detailed settings for auditory, whisker, and light stimuli, including duration, amplitude, and frequency parameters, as well as settings for behavior cameras and stimulus tasks.

And many more buttons and features...

The core purpose of this code is to create and control an interactive GUI for configuring and running a behavior detection experiment, with various customizable options for session types and parameters. All of these are gathered in the `handles` struct object, which is copied as `handles2give` as a global variables that can be used by the other scripts of the code.

**Note**: when you use the GUI for behavioural experiments, it's good to locally save the `DetectionGUI.m` file with your current presets e.g. `ABXXX`, data folders, task parameters, etc., so that you don't have to specify them before each behavioural session (you'll save a lot of time). 😉 

## Adding more features in the GUI

The general philosophy with the GUI is to **not** overburden it features that are too specific, or unrelated to behaviour. Thus, there are some general comments about adding new features to the GUI.

- First, can you achieve the same purpose without adding a new feature? Ask someone in case of doubt. 😃 
- If you have a very good improvement idea, it's useful to share it first with other lab members! Perhaps the feature already exists somewhere or is implemented in a different way!
- Any addition to the GUI - and to the code in general - must be reviewed by other members in the lab.
- To add features to the GUI, one must open the `guide` and select the `DetectionGUI.fig` file to open the Edit mode.
- Any new buttons added in the Edit mode of the GUI will be immediately added to the `DetectionGUI.m`, even if you end up not keeping the feature. Therefore, go back to the `.m` file and make sure you haven't added any unnecessary functions (these often have non-explicit names e.g. "checkbox37")!
