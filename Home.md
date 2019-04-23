The file test.py is calculating the similarity percent using MFCC (mel frequency cepstral coefficients) between etalon and checking signal.
There is an etalon sound and a signal that should be checked, so the program is removing elements from the signal and etalon sound front and back parts if those elements are smaller than the 10% of the average of signal amplitudes, than making new .wav file with already cuted amplitudes array, after that it takes the name of the new filename and stretching the new signal file to make it as the same length as the etalon sound , than it`s counting the MFCC of those two signals and than we find that the MFCC arrays have the same length so next the program gets the "delta" between those signals ( for example ` we have MFCC`s [5,5,5,5] and we get signal [1,1,1,1] .It`s the same signal and the delta is - 4 ).To count delta I used a formula , and its the square root of the difference between the square average of the etalon and signal elements difference and the elements square difference average. Using delta I subtracted from all signal elements the delta. Now I get MFCC arrays (2D) after that the program is counting the percentage of similarity between those arrays and we get the percentage.

In test.py where used some functions `

## main()
This function is getting the names of audio files that should be compared ( first as etalon second as signal ) and calling get_data_from_file(), cut() , stretch_files(), get_mfcc(), remove_deltas(), compare() functions.

## get_data_from_file()
This function is getting the array of amplitudes and takes one of the arrays inside that array because can be signals that were spoken with two channels so I will have 2D array .

## cut()
This function is is removing elements from the signal and etalon sound front and back parts if those elements are smaller than the 10% of the average of signal amplitudes, than making new .wav file with already cuted amplitudes array.

## stretch_files()
This function gets new etalon and signal filenames , finding their amplitude arrays and finding the "factor" ` the attitude of the length of etalon and the length of signal amplitude arrays, than passing it to stretch().

## stretch()
This function stretches the signal and make it the same length with etalon sound. After that it makes a new file with new name using stretched array and returns the name of the new file.

## get_mfcc()
This function gets the signal array and the filename and counting the MFCC for each signal.

## remove_deltas()
This function gets etalon and the signal MFCC arrays and trying to make those arrays similar as I showed in the example.

## compare()
This function compares two signals and gets the similarity percent .To count it I used a formula from statistical analysis , I counted chi square ( it`s the factor of difference between two distributions ). After that it returns the mean similarity percent.



## The problems with the code 
There are some problems with my code. The first is that ,if I will have one channel signal I will have an error that i still couldn't fix, and the second is that there are .wav files that the "factor" between them is such that the signals had different length and it causes an error , but i compared my 07.wav file with other files in the directory and with those files I had not any problem .