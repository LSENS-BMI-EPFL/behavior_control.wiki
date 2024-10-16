# Stimulus and sound calibration

Stimulus and sound calibration is not performed like for whisker stimulation i.e. with a script that saves calibrated data.
This assumes the behavioural setup is already equipped for sound delivery and audio mixer settings are fixed.

## Workflow
- Get the soundmeter and set the unit to dBA (which is like dB for most relevant frequencies).
- Note down the sound intensity values of your computer (both in Speakers and System Settings).
- Keep these values fixed

### Calibration of white noise / background noise
- Use an audio player (typically VLC, as it supports many file formats and comes with many codecs) to play your noise .wav file c
- Place soundmeter tip where mouse ear would be (at output of sound tubes)
- Measure sound level
- Repeat for different values of the the sound intensity of your audio player e.g. 20-40-60-80-100% to observe if if there is a nonlinear relationship between sound intensity and dB values
- Find sound intensity such that you get your desired background noise level (e.g. 74dB)

### Calibration of auditory stimuli
- Same procedure as above, except use the behaviour GUI to deliver sound
- Calibration is done for sounds longer than stimulus duration (10ms): set sound duration to 1000ms
   - As dB values are shown in real time, it is hard to use this soundmeter for shorter durations
- Measure several 1s-long stimuli to get an average
- Calibrate by changing the amplitude value in the GUI (volt)

