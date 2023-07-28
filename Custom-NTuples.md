# Producing Custom NTuples

## Some Motivation
The standard NanoAOD from CMS is not containing some pieces of information for space reduction. One important information for example is the prescale information for triggers. 
Also for any study concerning future deployments one has to modify HLT configuration and re-run on `RAW` events. In this case NanoAOD for data do not even exist! (Not to mention future detector developments - like HL-LHC triggers) 
To cope with these problems we make custom NTuples with the [JMETriggerAnalysis](https://github.com/cms-jet/JMETriggerAnalysis) framework. And then run the processor on those NTuples. 

Bellow you can find info for:
- Producing the custom NTuples using MiniAOD/RAW.
- Variables description.
- Processing with Cofftea.
   
## JMETriggerAnalysis Framework Setup
To setup the framework use the following commands:
```bash
cmsrel CMSSW_13_0_7_patch1
cd CMSSW_13_0_7_patch1/src
cmsenv
git clone https://github.com/theochatzis/JMETriggerAnalysis.git -b run3_13_0_X
scram b -j 12
```
(Temporarily available only in Theo Chatzistavrou repo - soon will be integrated in official framework)