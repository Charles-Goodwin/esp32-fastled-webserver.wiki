# Code Changes
Annotated code should be self explanatory but it's always nice to have an overview to help better put it into context.
### XYMatrix  
FastLED comes with many effects with accompanying examples but they are mainly aimed at a single led strip with the one exception XYMatrix. This basically accepts xy coordinates and returns the serial position of the led. It is able to do this whether you configure the led strips in a serpentine fashion running back and forth or all running in the same direction as illustrated below:
  
Serpentine Configuration / Alternative Configuration  
![Chosen Configuration](https://lh3.googleusercontent.com/FiLOofTxFIJW4WikY_hvRKIZxhBbWbX0kEC_5uR_avw4VgvJhH1BNgRNVccCFqitmDIG34fu1nFLkAVk1IoJB9SUyY6Jw7e8gtewdJHW4ktDCtAYh3Gkz1DER9rpYt6uqyRlMREzzZOyDUcV9EM9mMuQx3IUOZE347UwKm9xjvDd30-_vP2RR5yhfqUUoBeCtoCLn9cS9Eoa33ND_OLHkassCEPuGkqmEyZOHqz3LCCr008XrFzGaH2m8G2NSIXPFegu9e2mDz-dJORTMykcdA2Opn--o8UPsVybER2Ur7c-YoajHb6be-9h2SK9Vu9-9jAnKxeS4D_fTnRtHUpc4hl1dNN5WWJlDG-ROZgwdQpPZP5GR22sEUCM4r-OFmUbtGbveH0lOmgJ2fOtUwU9KeqJwQI59iYqUp9cpMdjyeVPB3_8m8gvgpU1sid6qYLcZGNejtGWIFBGLjkeyKiVTFTBzcF6UGmwqgCN8ydTZhSVrmWFEH5evndZSkOW-sm5y4Ra5JSt7Zoq9_uCsXzDu5G1qMF304Dl5D2UruBjPriBIhxjNIqbQRvZqz3YNTr7X1ADZNqho1gEkT-e0JFhqTbkrzkJ9lRNAQH_oV1r8dUFxSI9cwtbxWsrKBpv78diJkZocMhWMswUf1QAIoWtMGHp1JEQ003NOe2GO2ymaT3Nb3VPa0y-CviiTNqa3_-DiNqsY54fND6zXRki2dO7afBqHPulHcPaBhG-8fCoYnqGWViQb17ST0k=w166-h264-no)
![Alternative configuration](https://lh3.googleusercontent.com/b2_gxWHYe6o3EZpbfBKPe_rfNXsuUViCB9zVQh-ZVTTcSMwuweuPYsebV-U9xtJXgf8AjtTDypFxGVBiaD5XTnylETaUFJITBI63NJHkdA-SeppNX4h7mO9INEBy7hX-QVJb9wt7Fqe2qMCVrZnslz0AGyXDvPWk0LfRe9a2q5DjZSfSt7R09wjs3lDPoykUTNmu3nGv_Z95xN9wLGg1MOwevEC40KUU3QVaIruasi4ypZSkHu3vbyRhSKgpd8FUXJWmzg1oEIfx1E9a0KEtcebLXh4O-EDNN4IhGd4_Dzd0fqIkhocGS6pJadq6gmy3jRmx61Z9dl4BMHXuNL_KEGb4kRsbt6r2DylrCzEp3dn41IKAuimZDNeCFmm3w_7RrNKrZBB9TdFIOhBTTZsmKZItdfPfJCC7risoYMmeJ96_K7JUklA-xWoQDkXsddjTvPVGgAmgRKKh-sPV1GOriCE_6ZDq6_ui0GkZjM1etc0vR80L6qigrvUVfID96rPxF9sUuOCiz-lIV-GzeWindogkTiukmNHRJFVF6yx3oKo5qu2MHzr39QgCGbpPeZTXlfH3VspxsuXNhWLXPaZX0CAODpdyWS8DDlEJ0iir2w5gGhpn2DiI5chYyOEB12mUhXEVbpmy8kgsw-eMGvDYDQQScpGV9swZSKyk7io29J8AjOwHavxTlzQ_N8n8p5AclfR58me95YuADRhSTFEVY7jhMVg4SI46LBRDAtlDmRBPbrS3dUMR6kg=w200-h265-no)

The maths was fun and eventually I came up with my first stab which you can take a look at in the xy.h file

## New Patterns  
So now that I have my XY function I can turn my attention to building some genuine matrix led patterns.

* **Falling code**  
To celebrate my new matrix I've come up with my own version of falling code from the Matrix movie. I added this as a new function within the patterns file.

* **Fire ** 
This is a matrix take on the original fire pattern created by Mark Kriegsman. OMG - see what I have just done there; I've practically just set fire to my bed - I just hope it isn't an omen!

* **waveFlag  **
This is a work in progress. I'm sure it will need a few iterations before I manage to successfully load csv files from spiffs 




 