# Outputs & NWB files

During and at the end of the behavioural session, the software outputs several files that are then used to create NWB files.
**Note**: the code does not generate NWB files directly.

### Output files
**Session information:** `session_config.json`: text file containing default parameters used at GUI initialization, saving session-wide parameters, such as:
* `date`, `time`, `mouse_name`, `behaviour_directory`
* `twophoton_session` : a boolean to specifiy if sessios was a two-photon experiment
* `ephys_session`: idem for electrophysiolgy session
* `opto_session`, `chemo_session`, etc.: idem if experiment contains specific interventions, non-mutually exclusive
* `behaviour_type`: string, which type of behaviour was run e.g. "auditory"/"whisker" for auditory/whisker detection tasks; entered by user (this field can be more task-specific, e.g. summarized by a set of task parameters). **Using the correct identifier for behaviour type is important as this is used for NWB file creation.**
* `min_iti`, `max_iti`: lower and upper bounds for inter-trial intervals (ITIs) sampling
* `response_window`: duration of response window
* `wh_reward`: boolean if whisker trials were rewarded by default throughout the entire session
* `aud_reward`: idem for auditory trials
* `mouse_weight_before`: weight of mouse before session

etc.

**Trial information**: `results.csv`: trial-based file, appended after each trial during the session. This file contains trial-by-trial parameters, such as:
* `trial_number`: index of trial
* `trial_time`: time of trial, relative to session start, in seconds (MATLAB tic/toc)
* `is_stim`: boolean, if trial is a stimulus trial
* `is_whisker`: boolean, if trial is a whisker stimulus trial
* `wh_stim_duration`: duration of whisker stimulus
* `lick_flag`: boolean, if mouse has licked in response window
* `reaction_time`: lick reaction time, in seconds
* `iti`: inter-trial interval that preceded trial onset, in milliseconds
* `perf`: categorical encoding for performance/trial outcome

etc.

**Continuous behavioural events and epochs**: `log_continuous.bin`: binary file containing 5000Hz sampled analog data acquired during the entire session. The number of channels should be that of the `Log_S` session object. 

### Integration with NWB files

- These files are then used by [NWB_converter](https://github.com/LSENS-BMI-EPFL/NWB_converter) (the behaviour converter mostly) to generate NWB files. See the related code to know more. 
- It is possible and desired to have NWB files that only contain behavioural data, before preprocessing of neural/video data is finished. 
- **Important note ⚠️**: **behavior_control** and **NWB_converter** work hand-in-hand. Therefore any required updates/changes made in the **behavior_control** and its output files may require corresponding updates in the NWB data creation code, **for the entire lab**. For this reason, it is important to  consider carefully whether any changes are really needed. For this, the best is to discuss with other lab members first!  🙂