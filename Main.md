# Description
_FECGSYN_ is a realistic non-invasive foetal ECG (NI-FECG) generator that uses the Gaussian ECG model originally introduced by McSharry et al (2003). The toolbox generates synthetic  NI-FECG mixtures considering various user-defined settings, e.g. noise sources, heart rate and heart rate variability, rotation of the maternal and foetal heart axes due to respiration, foetus movement, contractions, ectopic beats and multiple pregnancy. Any number of electrodes can be freely placed on the maternal abdomen. The synthetic ECG simulator is a good tool for modelling realistic FECG-MECG mixtures and specific events such as abrupt heart rate increase, in order to benchmark signal processing algorithms on realistic  data and for scenarios that resemble important clinical events. 

_FECGSYN_ is fruit of the collaboration between the Department of Engineering Science, University of Oxford (DES-OX) and the Institute of Biomedical Engineering, TU Dresden (IBMT-TUD). The authors are <a href="mailto:joachim.behar@eng.ox.ac.uk?subject=[GitHub - FECGSYN toolbox]">Joachim Behar</a> (DES-OX), <a href="mailto:fernando.andreotti@mailbox.tu-dresden.de?subject=[GitHub - FECGSYN toolbox]">Fernando Andreotti</a> (IBMT-TUD), <a href="mailto:julien.oster@eng.ox.ac.uk?subject=[GitHub - FECGSYN toolbox]">Julien Oster</a> (DES-OX), <a href="mailto:sebastian.zaunseder@tu-dresden.de?subject=[GitHub - FECGSYN toolbox]">Sebastian Zaunseder</a> (IBMT-TUD) and <a href="mailto:gari@alum.mit.edu?subject=[GitHub - FECGSYN toolbox]">Gari D. Clifford (DES-OX) </a>.


# Getting started

`git clone https://github.com/fernandoandreotti/fecgsyn.git`

# Documentation

# Collaborating 
A stable version of the source code for MATLAB and Octave is available here. For developers, a Git repository with the latest modifications is also available here. A standalone applications (using the MATLAB Compiler Runtime) is also available here. The source code comes with a graphical user interface that was contributed by Mohsan Alvi (DES-OX). All the code is freely available under the GNU GPL (General Public License). A log of the changes made to this Physionet webpage is available here. 

# References