# Overview 
We will outline some of the high-level goals and design requirements for this new version of AEIC here.  

[Aviation Emissions Inventory Code](https://zenodo.org/records/6461767) (AEIC) was initially written over a decade ago (~2013) and has since seen several ad-hoc iterations of additions, bug-fixes and "clean-ups" by several students who've passed through LAE but has largely been undocumented and the MATLAB code has several stubborn traces of non-ideal design choices that make "fixing" the original less attractive than effectively a complete re-write. With that context we outline below, the key goals, purposes and design features that the new AEIC should have.  

# Overall Goals

AEIC primarily serves to provide a 4D emissions inventory of commercial aviation for use in global chemistry transport models such as GEOS-Chem to quantify the environmental impact of aviation emissions and its distribution.

## Typical inputs, modeling, and outputs
The main types of inputs to AEIC have *historically* been: 
1. aircraft schedule data (e.g., [OAG](https://www.oag.com/airline-schedules-data) schedule data)
1. aircraft performance models,
1. knowledge about aircraft and engine combinations,
1. weather data. 

AEIC then models:
1. how these airplanes fly between origin-destination pairs (e.g., great circle distances, wind optimized routes etc.), 
1. emissions characteristics 

AEIC then provides:
1. chorded aircraft missions, 
1. gridded emissions. 

 

