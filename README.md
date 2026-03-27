import numpy as np
import math
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit #these are all of the import statements

ic=0.93 # this is the initial capsaicin concentration from our standards in mg/mL
standardc=np.array([ic,ic/2,ic/4,ic/8]) # this creates an array of the standard concentrations used
HPLCpA=np.array([130.43213,64.81270,32.22641,16.14879]) # this is the data from the HPLC of the peak area corresponding to the standard concentrations

def line(x,m,b): # linear function is created to use with curve fit for best fit line
    function = m*x+b
    return function

params, pcov = curve_fit(line, standardc, HPLCpA) # this uses the curve fit to find the best fit line
y_fit = line(standardc, params[0], params[1]) # these are points on the best fit line

plt.scatter(standardc, HPLCpA) # plotting the calibration curve and best fit line
plt.plot(standardc, y_fit)
plt.xlabel('Capsaicin concentration in standard solution (mg/mL)')
plt.ylabel('HPLC response (mAU*s)')

def scovilles(concentration): # this converts the peak area of our samples directly into the initial scoville concentration of the hot sauce
    value = (concentration*800000)
    return value
    
DaBomb = np.array([44.93234,45.32148,45.81933]) # these are the direct peak area values of da bomb hot sauce from HPLC

def pA2c(pA): # this function converts peak area from hplc to concentration in mg/mL 
    concentration = (pA-params[1])/params[0]
    return concentration

deathsaucewidths = np.array([22,24,23]) #approximate widths in seconds of the HPLC result for death sauce, peaks were too small for hplc to automatically calc
#heights were a standard .25 mAU's

DeathSauce = []
for values in deathsaucewidths: # this creates an array of approximate peak areas for death sauce. the .125 value comes from a curve approximation, .5 * peak width at 0 times peak height where h = .2 consistently
    DeathSauce.append(values*.125)

DaBombSHU = scovilles(pA2c(DaBomb))
DeathSauceSHU = scovilles(pA2c(DeathSauce))


def CI95(hotsauce): # here is the 95% CI function for our samples, using t for df-1 =2 and n = 3
    confidence = (4.303*np.std(hotsauce))/np.sqrt(3)
    return confidence

print('There are ' + str(np.round(np.mean(DaBombSHU))) + ' +- ' + str(np.round(CI95(DaBombSHU))) + ' SHU in Da Bomb hot sauce') # print statements summarizing our findings
print('There are ' + str(np.round(np.mean(DeathSauceSHU))) + ' +- ' + str(np.round(CI95(DeathSauceSHU))) + ' SHU in Mega Death hot sauce')
