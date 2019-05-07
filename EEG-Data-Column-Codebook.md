##### 0. General Info

EEG measures brain activity and is typically recorded at 256Hz from 22 electrodes adhered to standard positions on a patient’s scalp. The data stored in our database is a preprocessed version of these 256Hz data. Various mathematical procedures have been applied to the 256Hz data and eventually generate a total of `6037` columns `1Hz` data. This codebook explains the clinical and mathematical meaning of each column. We expect that researchers in the field of data analytics and machine learning would find this document especially helpful in tasks such as feature extraction and correlation exploration. 


The column names in the database is encoded into a form of `Ix_y`, where `I` is the prefix letter, followed by two integers `x` and `y` with an underscore between them. All the columns generally falls into one of the 13 categories introduced later. The `x` values, ranging from 1 to 270, encodes the measurement categories as the following table.

x|measurement
-----|-----
1|Artifact Intensity
2|Electrode Signal Quality
3|Seizure Probability
4 - 42|FFT (Fast Fourier Transformation) Spectrogram
43 - 81|aEEG
82 - 120|Peak Envelope, 0 - 25 Hz
121 - 159|Rhythmicity Spectrogram
160 - 171|Asymmetry EASI/REASI
172 - 176|Relative Asymmetry Spectrogram
177 - 191|Spikes
192 - 230|Suppression Ratio
231 - 269|aEEG+ (0.16 - 25Hz) (LFF 1 sec, HFF 25 Hz, custom (off))
270|Time

##### 1. Artifact Intensity
- `x = 1`
- `y = [1, 3]`
- There are 3 columns in this category, each of which is ***#NEEDS EXPLANATION#***

    y|measure|
    ------|-----|
    1|Muscle|
    2|V-Eye|
    3|L-Eye|

##### 2. Electrode Signal Quality
- `x = 2`
- `y = [1, 24]`
- There are 24 columns in this category, each of which is the signal quality of the specific electrode. 

    y|electrode|y|electrode|y|electrode
    ------|-----|------|-----|------|-----
    1|Fp1|9|A1|17|F4
    2|F7|10|Fz|18|C4
    3|T3|11|Cz|19|P4
    4|T5|12|Fp2|20|A2
    5|O1|13|F8|21|Pz
    6|F3|14|T4|22|T1
    7|C3|15|T6|23|T2
    8|P3|16|O2|24|Ref

- The range of the values: `[0,1]` ***#NEEDS CONFIRMATION#***


##### 3. Seizure Probability
- `x = 3`
- `y = 1`
- There is only one column in this category, which is the seizure probability computed by the ***#NEEDS EXPLANATION#***

##### 4. FFT (Fast Fourier Transformation) Spectrogram
- `x = [4, 42]`
- `y = [1, 40]`
- There are three different subcategories for FFT spectrogram values, encoded into the `x` values. 
    - `I4_y` and `I5_y` are the mean values of all the electrodes in the left and right hemisphere, respectively.
    - `I6_y` to `I24_y` are the mean value voltage difference of a single electrode against all other 17 electrodes.
    - `I25_y ` to `I42_y` are the voltage difference of two adjacent electrodes.

    x| electrode |x| electrode |x| electrode
    ------|-----|------|-----|------|-----
    4|Left Hemisphere|6|Cz-Av17|25|CZ-PZ
    5|Right Hemisphere|7|Pz-Av17|26|Fz-Cz
    |||6|Cz-Av17|25|CZ-PZ
    |||7|Pz-Av17|26|Fz-Cz
    |||8|Fz-Av17|27|P4-O2
    |||9|P4-Av17|28|C4-P4
    |||10|C4-Av17|29|F4-C4
    |||11|F4-Av17|30|FP2-F4
    |||12|P3-Av17|31|P3-O1
    |||13|C3-Av17|32|C3-P3
    |||14|F3-Av17|33|F3-C3
    |||15|O2-Av17|34|FP1-F3
    |||16|T6-Av17|35|T6-O2
    |||17|T4-Av17|36|T4-T6
    |||18|F8-Av17|37|F8-T4
    |||19|Fp2-Av17|38|FP2-F8
    |||20|O1-Av17|39|T5-O1
    |||21|T5-Av17|40|T3-T5
    |||22|T3-Av17|41|F7-T3
    |||23|F7-Av17|42|FP1-F7
    |||24|Fp1-Av17||

- The `y` values encode the different frequency range of the FFT spectrogram. The frequency ranges from `0Hz` to `0.5Hz` on `y = 1`, increasing in a step of `0.5Hz` for each increment of `y`. 

    y|freq.|y|freq.|y|freq.|y|freq.
    ------|-----|------|-----|------|-----|------|-----
    1|0 - 0.5 Hz|11|5 - 5.5 Hz|21|10 - 10.5 Hz|31|15 - 15.5 Hz
    2|0.5 - 1 Hz|12|5.5 - 6 Hz|22|10.5 - 11 Hz|32|15.5 - 16 Hz
    3|1 - 1.5 Hz|13|6 - 6.5 Hz|23|11 - 11.5 Hz|33|16 - 16.5 Hz
    4|1.5 - 2 Hz|14|6.5 - 7 Hz|24|11.5 - 12 Hz|34|16.5 - 17 Hz
    5|2 - 2.5 Hz|15|7 - 7.5 Hz|25|12 - 12.5 Hz|35|17 - 17.5 Hz
    6|2.5 - 3 Hz|16|7.5 - 8 Hz|26|12.5 - 13 Hz|36|17.5 - 18 Hz
    7|3 - 3.5 Hz|17|8 - 8.5 Hz|27|13 - 13.5 Hz|37|18 - 18.5 Hz
    8|3.5 - 4 Hz|18|8.5 - 9 Hz|28|13.5 - 14 Hz|38|18.5 - 19 Hz
    9|4 - 4.5 Hz|19|9 - 9.5 Hz|29|14 - 14.5 Hz|39|19 - 19.5 Hz
    10|4.5 - 5 Hz|20|9.5 - 10 Hz|30|14.5 - 15 Hz|40|19.5 - 20 Hz

##### 5. aEEG
- `x = [43, 81]`
- `y = [1, 5]`
- There are three different subcategories for aEEG values, encoded into the `x` values. 
    - `I43_y` and `I44_y` are the mean values of all the electrodes in the left and right hemisphere, respectively.
    - `I45_y` to `I63_y` are the mean value voltage difference of a single electrode against all other 17 electrodes.
    - `I64_y ` to `I81_y` are the voltage difference of two adjacent electrodes.

    x| electrode |x| electrode |x| electrode
    ------|-----|------|-----|------|-----
    43|Left Hemisphere|45|Cz-Av17|64|CZ-PZ
    44|Right Hemisphere|46|Pz-Av17|65|Fz-Cz
    |||47|Fz-Av17|66|P4-O2
    |||48|P4-Av17|67|C4-P4
    |||49|C4-Av17|68|F4-C4
    |||50|F4-Av17|69|FP2-F4
    |||51|P3-Av17|70|P3-O1
    |||52|C3-Av17|71|C3-P3
    |||53|F3-Av17|72|F3-C3
    |||54|O2-Av17|73|FP1-F3
    |||55|T6-Av17|74|T6-O2
    |||56|T4-Av17|75|T4-T6
    |||57|F8-Av17|76|F8-T4
    |||58|Fp2-Av17|77|FP2-F8
    |||59|O1-Av17|78|T5-O1
    |||60|T5-Av17|79|T3-T5
    |||61|T3-Av17|80|F7-T3
    |||62|F7-Av17|81|FP1-F7
    |||63|Fp1-Av17|||

- The `y` values encode the different methods used in downsampling the 256Hz data into 1Hz aEEG values. 

    y|method|
    ------|-----
    1|Max
    2|Min
    3|Median
    4|75 Percentile
    5|25 Percentile

##### 6. Peak Envelope, 0 - 25 Hz
- `x = [82, 120]`
- `y = 1`
- There are three different subcategories for peak envelope power values in the range of 0 - 25Hz, encoded into the `x` values. 
    - `I82_y` and `I83_y` are the mean values of all the electrodes in the left and right hemisphere, respectively.
    - `I84_y` to `I102_y` are the mean value voltage difference of a single electrode against all other 17 electrodes.
    - `I103_y ` to `I120_y` are the voltage difference of two adjacent electrodes.

    x| electrode |x| electrode |x| electrode
    ------|-----|------|-----|------|-----
    82|Left Hemisphere|84|Cz-Av17|103|CZ-PZ
    83|Right Hemisphere|85|Pz-Av17|104|Fz-Cz
    |||86|Fz-Av17|105|P4-O2
    |||87|P4-Av17|106|C4-P4
    |||88|C4-Av17|107|F4-C4
    |||89|F4-Av17|108|FP2-F4
    |||90|P3-Av17|109|P3-O1
    |||91|C3-Av17|110|C3-P3
    |||92|F3-Av17|111|F3-C3
    |||93|O2-Av17|112|FP1-F3
    |||94|T6-Av17|113|T6-O2
    |||95|T4-Av17|114|T4-T6
    |||96|F8-Av17|115|F8-T4
    |||97|Fp2-Av17|116|FP2-F8
    |||98|O1-Av17|117|T5-O1
    |||99|T5-Av17|118|T3-T5
    |||100|T3-Av17|119|F7-T3
    |||101|F7-Av17|120|FP1-F7
    |||102|Fp1-Av17|||
- There is only one `y` in each group, representing the peak envelope power of the selected electrodes.

##### 7. Rhythmicity Spectrogram
- `x = [121, 159]`
- `y = [1, 97]`
- There are three different subcategories for rhythmicity spectrogram values, encoded into the `x` values. 
    - `I121_y` and `I122_y` are the mean values of all the electrodes in the left and right hemisphere, respectively.
    - `I123_y` to `I141_y` are the mean value voltage difference of a single electrode against all other 17 electrodes.
    - `I142_y ` to `I159_y` are the voltage difference of two adjacent electrodes.

    x| electrode |x| electrode |x| electrode
    ------|-----|------|-----|------|-----
    121|Left Hemisphere|123|Cz-Av17|142|CZ-PZ
    122|Right Hemisphere|124|Pz-Av17|143|Fz-Cz
    |||125|Fz-Av17|144|P4-O2
    |||126|P4-Av17|145|C4-P4
    |||127|C4-Av17|146|F4-C4
    |||128|F4-Av17|147|FP2-F4
    |||129|P3-Av17|148|P3-O1
    |||130|C3-Av17|149|C3-P3
    |||131|F3-Av17|150|F3-C3
    |||132|O2-Av17|151|FP1-F3
    |||133|T6-Av17|152|T6-O2
    |||134|T4-Av17|153|T4-T6
    |||135|F8-Av17|154|F8-T4
    |||136|Fp2-Av17|155|FP2-F8
    |||137|O1-Av17|156|T5-O1
    |||138|T5-Av17|157|T3-T5
    |||139|T3-Av17|158|F7-T3
    |||140|F7-Av17|159|FP1-F7
    |||141|Fp1-Av17|||
- The `y` values encode the different frequency range of the rhythmicity spectrogram. The frequency range of 0 - 20Hz were separated into 97 intervals with unequal interval lengths. ***#POSSIBLE EXPLANATION ON INEQUALITY OF INTERVAL LENGTH#***

    y|freq.|y|freq.|y|freq.|y|freq.
    ------|-----|------|-----|------|-----|------|-----
    1|0 - 0.002 Hz|26|1.329 - 1.437 Hz|51|5.314 - 5.529 Hz|76|11.957 - 12.278 Hz
    2|0.002 - 0.009 Hz|27|1.437 - 1.55 Hz|52|5.529 - 5.748 Hz|77|12.278 - 12.603 Hz
    3|0.009 - 0.019 Hz|28|1.55 - 1.666 Hz|53|5.748 - 5.971 Hz|78|12.603 - 12.932 Hz
    4|0.019 - 0.034 Hz|29|1.666 - 1.788 Hz|54|5.971 - 6.198 Hz|79|12.932 - 13.266 Hz
    5|0.034 - 0.053 Hz|30|1.788 - 1.913 Hz|55|6.198 - 6.43 Hz|80|13.266 - 13.604 Hz
    6|0.053 - 0.077 Hz|31|1.913 - 2.043 Hz|56|6.43 - 6.666 Hz|81|13.604 - 13.946 Hz
    7|0.077 - 0.104 Hz|32|2.043 - 2.177 Hz|57|6.666 - 6.906 Hz|82|13.946 - 14.293 Hz
    8|0.104 - 0.136 Hz|33|2.177 - 2.315 Hz|58|6.906 - 7.151 Hz|83|14.293 - 14.643 Hz
    9|0.136 - 0.172 Hz|34|2.315 - 2.457 Hz|59|7.151 - 7.399 Hz|84|14.643 - 14.998 Hz
    10|0.172 - 0.213 Hz|35|2.457 - 2.604 Hz|60|7.399 - 7.652 Hz|85|14.998 - 15.358 Hz
    11|0.213 - 0.257 Hz|36|2.604 - 2.755 Hz|61|7.652 - 7.909 Hz|86|15.358 - 15.721 Hz
    12|0.257 - 0.306 Hz|37|2.755 - 2.91 Hz|62|7.909 - 8.171 Hz|87|15.721 - 16.089 Hz
    13|0.306 - 0.359 Hz|38|2.91 - 3.069 Hz|63|8.171 - 8.437 Hz|88|16.089 - 16.461 Hz
    14|0.359 - 0.417 Hz|39|3.069 - 3.233 Hz|64|8.437 - 8.707 Hz|89|16.461 - 16.837 Hz
    15|0.417 - 0.478 Hz|40|3.233 - 3.401 Hz|65|8.707 - 8.981 Hz|90|16.837 - 17.218 Hz
    16|0.478 - 0.544 Hz|41|3.401 - 3.573 Hz|66|8.981 - 9.259 Hz|91|17.218 - 17.602 Hz
    17|0.544 - 0.614 Hz|42|3.573 - 3.75 Hz|67|9.259 - 9.542 Hz|92|17.602 - 17.991 Hz
    18|0.614 - 0.689 Hz|43|3.75 - 3.93 Hz|68|9.542 - 9.829 Hz|93|17.991 - 18.385 Hz
    19|0.689 - 0.767 Hz|44|3.93 - 4.115 Hz|69|9.829 - 10.12 Hz|94|18.385 - 18.782 Hz
    20|0.767 - 0.85 Hz|45|4.115 - 4.304 Hz|70|10.12 - 10.416 Hz|95|18.782 - 19.184 Hz
    21|0.85 - 0.937 Hz|46|4.304 - 4.498 Hz|71|10.416 - 10.715 Hz|96|19.184 - 19.59 Hz
    22|0.937 - 1.029 Hz|47|4.498 - 4.696 Hz|72|10.715 - 11.019 Hz|97|19.59 - 20 Hz
    23|1.029 - 1.124 Hz|48|4.696 - 4.897 Hz|73|11.019 - 11.327 Hz||
    24|1.124 - 1.224 Hz|49|4.897 - 5.104 Hz|74|11.327 - 11.64 Hz||
    25|1.224 - 1.329 Hz|50|5.104 - 5.314 Hz|75|11.64 - 11.957 Hz||

##### 8. Asymmetry EASI/REASI
- `x = [160, 171]`
- `y = 1`
- The `x` values encode multiple information pieces, including the index type, frequency interval and the location of the brain.

    x|index type|freq.|location
    -----|-----|-----|-----
    160|Absolute Index (EASI)|1 - 18 Hz|Hemi
    161|Relative Index (REASI)|1 - 5 Hz|Hemi
    162|Relative Index (REASI)|1 - 5 Hz|Parasagittal
    163|Relative Index (REASI)|1 - 5 Hz|Posterior
    164|Relative Index (REASI)|1 - 5 Hz|Temporal
    165|Relative Index (REASI)|6 - 14 Hz|Hemi
    166|Relative Index (REASI)|6 - 14 Hz|Parasagittal
    167|Relative Index (REASI)|6 - 14 Hz|Parasagittal
    168|Relative Index (REASI)|6 - 14 Hz|Posterior
    169|Relative Index (REASI)01|1 - 18 Hz|Hemi
    170|Relative Index (REASI)01|1 - 5 Hz|Hemi
    171|Relative Index (REASI)01|6 - 14 Hz|Hemi

- There is only one `y` in each group, representing the value of specific measurement.

##### 9. Relative Asymmetry Spectrogram
- `x = [172, 176]`
- `y = [1, 34]`
- The `x` values encode the location of the brain.

    x| location
    ------|-----
    172|Anterior
    173|Hemi
    174|Parasagittal
    175|Posterior
    176|Temporal
    
- The `y` values encode the different frequency range of the relative asymmetry spectrogram. The frequency ranges from `1Hz` to `1.5Hz` on `y = 1`, increasing in a step of `0.5Hz` for each increment of `y`. 

    y|freq.|y|freq.|y|freq.|y|freq.
    ------|-----|------|-----|------|-----|------|-----
    1|1 - 1.5 Hz|11|6 - 6.5 Hz|21|11 - 11.5 Hz|31|16 - 16.5 Hz
    2|1.5 - 2 Hz|12|6.5 - 7 Hz|22|11.5 - 12 Hz|32|16.5 - 17 Hz
    3|2 - 2.5 Hz|13|7 - 7.5 Hz|23|12 - 12.5 Hz|33|17 - 17.5 Hz
    4|2.5 - 3 Hz|14|7.5 - 8 Hz|24|12.5 - 13 Hz|34|17.5 - 18 Hz
    5|3 - 3.5 Hz|15|8 - 8.5 Hz|25|13 - 13.5 Hz||
    6|3.5 - 4 Hz|16|8.5 - 9 Hz|26|13.5 - 14 Hz||
    7|4 - 4.5 Hz|17|9 - 9.5 Hz|27|14 - 14.5 Hz||
    8|4.5 - 5 Hz|18|9.5 - 10 Hz|28|14.5 - 15 Hz||
    9|5 - 5.5 Hz|19|10 - 10.5 Hz|29|15 - 15.5 Hz||
    10|5.5 - 6 Hz|20|10.5 - 11 Hz|30|15.5 - 16 Hz||

##### 10. Spike
- `x = [177, 191]`
- `y = 1`
- Each of the `x` encodes a measurement method for the spike values.

    x|measurement
    -----|-----
    177|Spike Detections generalized (count per 10s)
    178|Spike Detections generalized (count per sec)
    179|Spike Detections left hemisphere (count per 10 sec)
    180|Spike Detections left hemisphere (count per sec)
    181|Spike Detections right hemisphere (count per 10 sec)
    182|Spike Detections right hemisphere (count per sec)
    183|Spike Detections vertex (count per sec)
    184|Spike Detections, all foci (count per sec)
    185|Spike Rate Threshold, right hemisphere >=3 per 10 sec, Spike Detections right hemisphere (count per 10 sec)
    186|Spike Rate Threshold, generalized >=3 per 10 sec, Spike Detections generalized (count per sec)
    187|Spike Rate Threshold, left hemisphere >=3 per 10 sec, Spike Detections left hemisphere (count per 10 sec)
    188|Spikes >=3 per ten seconds (blue=left, red=right, yellow=L&R)
    189|Spikes >=3 per ten seconds (blue=left, red=right, yellow=L&R)
    190|Spikes >=3 per ten seconds (blue=left, red=right, yellow=L&R), green=generalized)
    191|Spikes >=3 per ten seconds (blue=left, red=right, yellow=L&R), green=generalized)
- There is only one `y` in each group, representing the spike value of the selected measurement.


##### 11. Suppression Ratio
- `x = [192, 230]`
- `y = 1`
- There are three different subcategories for suppression ratio values, encoded into the `x` values. 
    - `I192_y` and `I193_y` are the mean values of all the electrodes in the left and right hemisphere, respectively.
    - `I194_y` to `I212_y` are the mean value voltage difference of a single electrode against all other 17 electrodes.
    - `I213_y ` to `I230_y` are the voltage difference of two adjacent electrodes.


    x| electrode |x| electrode |x| electrode
    ------|-----|------|-----|------|-----
    192|Left Hemisphere|194|Cz-Av17|213|CZ-PZ
    193|Right Hemisphere|195|Pz-Av17|214|Fz-Cz
    |||196|Fz-Av17|215|P4-O2
    |||197|P4-Av17|216|C4-P4
    |||198|C4-Av17|217|F4-C4
    |||199|F4-Av17|218|FP2-F4
    |||200|P3-Av17|219|P3-O1
    |||201|C3-Av17|220|C3-P3
    |||202|F3-Av17|221|F3-C3
    |||203|O2-Av17|222|FP1-F3
    |||204|T6-Av17|223|T6-O2
    |||205|T4-Av17|224|T4-T6
    |||206|F8-Av17|225|F8-T4
    |||207|Fp2-Av17|226|FP2-F8
    |||208|O1-Av17|227|T5-O1
    |||209|T5-Av17|228|T3-T5
    |||210|T3-Av17|229|F7-T3
    |||211|F7-Av17|230|FP1-F7
    |||212|Fp1-Av17|||
- There is only one `y` in each group, representing the suppression ratio of the selected electrodes.

##### 12. aEEG+ (0.16 - 25Hz) (LFF 1 sec, HFF 25 Hz, custom (off))
- `x = [231, 269]`
- `y = [1, 5]`
- There are three different subcategories for aEEG+ values, encoded into the `x` values. 
    - `I231_y` and `I232_y` are the mean values of all the electrodes in the left and right hemisphere, respectively.
    - `I233_y` to `I251_y` are the mean value voltage difference of a single electrode against all other 17 electrodes.
    - `I252_y ` to `I269_y` are the voltage difference of two adjacent electrodes.

    x| electrode |x| electrode |x| electrode
    ------|-----|------|-----|------|-----
    231|Left Hemisphere|233|Cz-Av17|252|CZ-PZ
    232|Right Hemisphere|234|Pz-Av17|253|Fz-Cz
    |||235|Fz-Av17|254|P4-O2
    |||236|P4-Av17|255|C4-P4
    |||237|C4-Av17|256|F4-C4
    |||238|F4-Av17|257|FP2-F4
    |||239|P3-Av17|258|P3-O1
    |||240|C3-Av17|259|C3-P3
    |||241|F3-Av17|260|F3-C3
    |||242|O2-Av17|261|FP1-F3
    |||243|T6-Av17|262|T6-O2
    |||244|T4-Av17|263|T4-T6
    |||245|F8-Av17|264|F8-T4
    |||246|Fp2-Av17|265|FP2-F8
    |||247|O1-Av17|266|T5-O1
    |||248|T5-Av17|267|T3-T5
    |||249|T3-Av17|268|F7-T3
    |||250|F7-Av17|269|FP1-F7
    |||251|Fp1-Av17|||
    
- The `y` values encode the different methods used in downsampling the 256Hz data into 1Hz aEEG values. 

    y|method|
    ------|-----
    1|Max
    2|Min
    3|Median
    4|75 Percentile
    5|25 Percentile

##### 13. Time
- `x = 270`
- `y = 1`
- No clear meaning. All values are 0 for this column. Should always be discarded in any analytical tasks.
