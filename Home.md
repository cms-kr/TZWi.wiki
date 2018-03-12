We are aiming to have full top quark analysis package on top of the [CMS NanoAOD](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookNanoAOD).

## Installation
Installation recipe is taken from the NanoAOD workbook.
```
cmsrel CMSSW_9_4_4
cd CMSSW_9_4_4/src
cmsenv

# the above is sufficient for a first version of NanoAOD
# in order to get the latest developments

git cms-merge-topic cms-nanoAOD:master
# create a branch directly on the nanoAOD branch, skipping the unnecessary merge commit from cms-merge-topic
git checkout -b nanoAOD cms-nanoAOD/master

# get also the support library
git clone https://github.com/cms-nanoAOD/nanoAOD-tools.git PhysicsTools/NanoAODTools

# compile it
scram b -j8
```

Then install addons
```
git clone https://github.com/jhgoh/AnalysisKeg
scram b -j8
```