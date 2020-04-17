# Code Changes
Annotated code should be self explanatory but it's always nice to have an overview to help better put it into context.
### XYMatrix  
FastLED comes with many effects with accompanying examples but they are mainly aimed at a single led strip with the one exception XYMatrix. This basically accepts xy coordinates and returns the serial position of the led. It is able to do this whether you configure the led strips in a serpentine fashion running back and forth or all running in the same direction as illustrated below:
  
 
![Serpentine Configuration](https://lh3.googleusercontent.com/DQ9DZmwkN8Qq3WvfhLcLM-xbPlay965rqq34O0BEvXgE_P2qzufGNhkwJEkwd9nQQZuO-76N387gkEdZ7JW2wQJ2qpIsmNNseC4WlHlpOHHyMLwz3vt8byoPC93B2k_C2YJ9zykmc46PjJ8vSN7VZEL2zXUUDMJ3Lem3N2HnzFN5-3flPmc2VZdZ_yfX3g9jKyFW0Uk1z71tctOZnsX4S8Nf7t6qkth-EFXJ3VruoHP0sx4PMNw-ZBqkPSR8To2jnKntQ953bYbeSQz552QWOYwW-n9xy1laoIrGgZWB-9T69vqYnLbaiGKCAS8iKk-rkobJUx7FixefioToqcRmjhW8w-HszUN9BmcE4P9UVUvlxX-dXWvU0uomg3vc5kT1T7sWGYL53o2N5yNV6VHiu0M2Sv2_HDLvcwsNM69e6JfTC4vXcd9eApqAoeDpoSowmPN3z06G6vuSURC6OSnBUIeIi0_lEkkw9jxVlGc4OxX1XK3CsdaUTfu0x1hDaVsN60mqWLQmphuNX8rPGcZ9wWp2H8t6waW54u2901wD-tYYOmkrObJpV4sMbzZTTZDFtKIfWArBRg1E1raxinG9fHFb2WMrnbkyzYXqnrc6yobXK39yiHxD9ZYIl5PzzRqhDghdzThCr4eucW9icDW1m8zouZHghQCNL5VoN6xxMCY1qxhccdTBM-OiQHgk-Cpbiy4jLQSjCEmTaKaI5Q3M7Ccdkj7jFh3cNnzuvAXxwWCuiw6OKVkOIfE=w165-h284-no)
![Alternative configuration](https://lh3.googleusercontent.com/goYJajAmjJUstvcypL_MH-6BZrPquAAk3EaOP67UIV0HtWZIbqqmEPr0UGGO2sF3CWx6ZU-Fnyy3ACCpycFSc3qZ9QeOjazx2upntLrSF0OzCQnLi_y7ZGa-dk-abzolx0hwy-7i8yBsWf-pVEHKFZzcy1FI96QgQzw9FtwWvQws3tVQ8Xhnj57cJu5upoQUOGynMMFetAt_qbD9hWOOZfb3G07yL7Y3RH5pfEmqjcVYkOUv9LV-86nIdAu-RHjoqOUOJUzW--EtbUpfDfPCrVswirUi5rLlhPtEa4NUP2IFZppfcyZFDzGUajTAQSzv9BTpC2sPsZAyxxs70xL5n9TFjQPbnJwa-mdJMlrX6jACFJcQn6H29U6zOI0RKPMjuiXT4Xzr05cANWRFWo03SHLZD1vLfic1cnb1Mu4Dn46HQA3EzXs9hehPYEtDrhScIMiBLBc_-HThjZlsB-i-1o1AkjZYB8kvjDuYqTcIJoAE2zjtAaLbhjxBDMxYGxqxDtK2RE6Rf1TVKttHPFaZlEwcS0vRX448thSL1m5X9SMLeq9zvWVZT-GKqngF1zuAuhi0VZcaQh0guuOOAQjEERs5MwiQIXv3Ry4JS5jpMWoaVQP1tVvcH2lWbZpsPK8QNh2-_2tIWvse42Qx9PGUCqJ_SIx3oEtSKpABPVkg2IMUfjIV93cvDrOpFxXf-uhWkhR3RARlSRkpgjeTybIEKGpc-yo6uMuCOlajbAzfG7gIvntNbS5J148=w200-h282-no)  
The maths was fun and eventually I came up with my first stab which you can take a look at in the xy.h file

## New Patterns  
So now that I have my XY function I can turn my attention to building some genuine matrix led patterns.

* **fallingCode**  
To celebrate my new matrix I've come up with my own version of falling code from the Matrix movie. I added this as a new function within the patterns file.

* **Fire**  
This is a matrix take on the original fire pattern created by Mark Kriegsman. OMG - see what I have just done there; I've practically just set fire to my bed - I just hope it isn't an omen!

* **waveFlag**  
This is a work in progress. I'm sure it will need a few iterations before I successfully manage to load the initial colours from a spiffs csv files. That said, you are welcome to cast your eye over the code and shout out any concerns

I guess I should also say at this point that I've somewhat automated generating the csv file values in a separate tab from the excel spreadsheet I showed earlier (see below) so that the task of collating the 447 pixel colours isn't too arduous :-)  
![Colour Matrix](https://lh3.googleusercontent.com/4hFPOZIJLmjVWkoXW990sx7zcNH6hvAONSv78Aq6Mr2KdZQVTL6dLhllwckh9hXg__cEeV2bq7c9V1G_n3VKzvVpDFtzc5CV5A5oYG4NuGXqkOFfbxqDo2BGXYmvayR69rz6m6eRTpWxOk0Cr8t5oyxdorzLFCQF-NyN5wtA7AzLFm3bMwNEqIfkx29wbrBb6qBSy7UgFlt51Utv2KUn-mmTHIjdOUTkhpMcX6hdIiVYEssABC0DeYYBz_NyTeALQuyoHUWwfykwqMi36GLVSNQYcy8MsXtAmj3v5zpotxPzLmlQWdluDRwVq5RJ5KJ8UaTOuSDMC7d_w7tJ8hiF51UFC08qSPga81fp3LEXp-GH8OWvXEmECkR14l6g_ZXRjOsf0Qk05mHXYgJKWnM_TtiDGUTHUkGbaBp8pYFEWBl0oKLWIDBdrUnr5sCrghZeb9Pf-aL1nhWVkZyYsd6bKrjMUmvaybXnHwNqVRWxpSHbAlb8nWEq0u35OyV7r_17UdKkzLEcMo-8FV71omWHsV0MwjrUOp991q8WAaXf8-Ig0u1Sjgl77LJJygkimDWAzgsl_mctXx1lgruJMnihVCBJGg2MoUq2efyqBjpSqSuCqkNSJkNwQEOARq87SRQUsQGdZL9UH_PP6NlJPWGlf_2U-Z-p_jqRJsGk-Rr5PmbhgAm6XtdPZixH6NQstrPDOjL05aua1whdw3V4e9mwL_5U3HF_HYw5xvWFO0QiI3fPdBZANzTX-Jc=w724-h507-no)
 



 