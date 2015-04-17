Each run script is set up to do different things. I usually process the data for each day separately until the end. 

As of right now, the order of running is typically:

* Truncate (limits the frequency range to 40-130 MHz)
* Rebin (rebins the truncated data to make it easier to work with)

I've updated these two for the Karoo data. The rest have not yet been updated. 

To prepare the calibration data for use, you then run:
*load_prep
*short_prep
*noise_prep
*term_prep 

After that the data should be ready for calibration. There are two versions, gsm_cal.py and dgsm_cal.py. Use dgsm_cal.py, as the other one was from an old version of the code. 

Next is foreground_subtract, which removes a polynomial from the calibrated data.

Finally, 

