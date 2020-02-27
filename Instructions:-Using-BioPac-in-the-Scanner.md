## Before acquiring data

### The IRB

You can include the following language in your IRB proposal under the MRI specific procedures section to allow a range of physiological and related measures in the scanner:

> PHYSIOLOGICAL MONITORING
>
> When performing fMRI studies, investigators frequently need supplemental physiological information to assist in the interpretation of fMRI data and/or correct for potential artifactual signals related to cardiac and respiration cycles. Noninvasive, MRI-compatible physiological monitoring devices measuring the electrocardiogram, respiration rate, blood oxygen saturation, eye gaze, blood pressure, and/or galvanic skin response may be used during MRI data acquisition.


### Supplies

- ECG
    - [Prep gel (ELPREP)](https://www.biopac.com/product/eegecgemgeog-prep-gel-114-g/) (for abrasion)
    - [Electrode gel (GEL100)](https://www.biopac.com/product/electrode-gel-250-g/)
    - [Electrodes (EL508)](https://www.biopac.com/product/disp-radiotranslucent-electrode-100pk/)
    - [Single-sided MR-compatible tape (TAPE1)](https://www.biopac.com/product/adhesive-tapes/)
- EDA
    - [Electrode gel (GEL101)](https://www.biopac.com/product/electrode-gel-isotonic-114-g/)
    - [Electrodes (EL509)](https://www.biopac.com/product/disp-rt-dry-electrode-100pk/)
    - [Single-sided MR-compatible tape (TAPE1)](https://www.biopac.com/product/adhesive-tapes/)
- Respiration
    - None (belt already purchased and available for use)

## ECG

1. Clean skin with alcohol or BIOPAC ELPREP skin prep gel where electrodes are to be placed.
1. Apply a drop of electrode gel (GEL100) to the sponge portion of electrodes (EL508) before attaching.
1. Place electrodes in a triangle around the heart.
1. Place electrodes at least 5 minutes in advance of recording.
1. Use MR-compatible tape to better attach electrodes. The tape should not touch the centers of the electrodes.
1. Once electrodes are placed on the skin, an impedance check should be made to determine the resistance between all the applied electrodes. Impedance checking, with BIOPAC’s ELCHECK, should be performed between Vin+ and GND, Vin- and GND and Vin+ to Vin-. For best electrode-based measurement performance, impedance levels should be 5 K ohms or less.

## EDA

0. **PARTICIPANT SHOULD NOT WASH HANDS BEFORE ELECTRODES ARE APPLIED.**
1. Clean skin with water only— do not use alcohol, soap, or skin prep gel.
    - Never abrade skin prior to recording EDA.
1. Use isotonic gel (GEL101) on the back of the electrodes.
1. Place electrodes on either side of the palm on the participant’s non-dominant hand, at least 5 minutes in advance of recording.
1. Use MR-compatible tape to further attach electrodes. The tape should not touch the centers of the electrodes.

## Respiration

NOTE: Respiration is done in the scan room. No advance preparation necessary.

1. Belt should sit around participant’s middle, either just below the chest (below bust line on female participants) or around the stomach, depending on which moves more when they breathe.
1. Belt should be tight, but with enough slack that participant can fit two or three fingers comfortably between band and stomach/chest.

## Recording with AcqKnowledge

1. Create a new data collection from an existing template
    - Create/Record a new experiment
    - Use recent graph template
    - Select the name of the protocol template you'll be using
2. Once leads are attached in the scan room, start recording and IMMEDIATELY press `Escape` to label the segment with a time stamp.
3. Continue recording through the scan session.
    - Tasks should send 5 or 0 through the trigger channel to annotate when they're running.
    - Time of each task can be inferred from the initial start time (hence the segment label) and the triggers.
4. If the participant gets out of the scanner for a bathroom break, stop recording. When the participant is hooked back up to BioPac after the break, start recording again and IMMEDIATELY press `Escape` to label this new segment with a time stamp.
5. When the session is finished, stop recording and save to a file.
