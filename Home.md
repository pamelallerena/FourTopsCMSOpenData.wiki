Welcome to the FourTopsCMSOpenData wiki!

This repository pretends to replicate the CMS paper [Search for standard model production of four top quarks in proton-proton collisions at 13 TeV in the single lepton+jets channel](http://cms-results.web.cern.ch/cms-results/public-results/publications/TOP-16-016/) using CMS Opendata. 

Some important (CMS Internal) links:
 - [CADI](https://cms.cern.ch/iCMS/analysisadmin/cadilines?line=TOP-16-016)
 - [AN](https://cms.cern.ch/iCMS/jsp/db_notes/noteInfo.jsp?cmsnoteid=CMS%20AN-2015/128)
 - [Approval talk](https://indico.cern.ch/event/559954/contributions/2260499/attachments/1316551/1976849/Approval.pdf)

## Datasets 

### 2015 Data

Dataset | Int. Lumi pb-1 | Global Tag | Links | Processed 
-- | -- | -- | -- | --
/SingleElectron/Run2015D-08Jun2016-v1 | 2256.38 | 76X_dataRun2_v15 | [1](https://opendata.cern.ch/record/24120) | No 
/SingleMuon/Run2015D-16Dec2015-v1 | 2256.38 |  76X_dataRun2_16Dec2015_v0 | [1](https://opendata.cern.ch/record/24119) | No

### Simulations

Dataset | Events | Generator order | Cross Section [/pb] | Links | Processed 
-- | -- | -- | -- | -- | --
/TTTTTuneCUETP8M113TeV-amcatnlo-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12ext1-v1 | 960KNeff=393K | NLO | 0.009 | [1](https://opendata.cern.ch/record/19957), [2](https://opendata.cern.ch/record/19956) | No
/TTTuneCUETP8M113TeV-powheg-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12ext3-v1/ | 97M | NLO | 831 | | Yes
/WJetsToLNuTuneCUETP8M113TeV-madgraphMLM-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12-v1 | 47M | LO | 61526 | | Yes
/DYJetsToLLM-50TuneCUETP8M113TeV-madgraphMLM-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12-v1 | 9M | LO | 6025 | | Yes
/STtWtop5finclusiveDecays13TeV-powheg-pythia8TuneCUETP8M1/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12-v1 | 1M | NLO | 35.6 | | Yes
/STtWantitop5finclusiveDecays13TeV-powheg-pythia8TuneCUETP8M1/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12-v1 | 1M | NLO | 35.6 | | Yes
/TTZToLLNuNuM-10TuneCUETP8M113TeV-amcatnlo-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12-v1 | 400KNeff=186K | NLO | 0.29 | | Yes
/TTWJetsToLNuTuneCUETP8M113TeV-amcatnloFXFX-madspin-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12-v1 | 250KNeff=129K | NLO | | 0.21 | Yes
/ttHTobbM12513TeVpowhegpythia8/RunIIFall15MiniAODv2-PU25nsData2015v176XmcRun2asymptoticv12-v1 | 4M | NLO | 0.29 | | Yes

## NanoAOD files

We created nanoAOD files from the OpenData CMS miniAOD files. The nanoAOD format is better described [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookNanoAOD). This is a _flat root_ format used in CMS. We follow the recipe from this [repository](https://github.com/cms-opendata-analyses/PhysObjectExtractorTool/tree/2012/PhysObjectExtractor/condor) to produce nanoAOD files for the CMS opendata. 

The variables stored in the nanoAOD file can be found [here](https://algomez.web.cern.ch/algomez/testWeb/PFNanoOpenData_size.html).

## Selection

The selection applied in this analysis is based on [this paper](http://cms-results.web.cern.ch/cms-results/public-results/publications/TOP-16-016/), and copied below:

### Trigger

Channel | HLT path
--- | ---
e + jets | HLT_Ele23_WPLoose_Gsf_v*
$\mu$ + jets | HLT_IsoMu18_v*

### Basic selection

After trigger selection, events are selected if:

Selection | Channel | Reason
--- | --- | ---
Exactly one isolated muon of pT > 26 GeV | $\mu$ + jets | One leptonic W decay
Veto additional lose muons of pT > 10 GeV | $\mu$ + jets | Keep channel orthogonal to dilepton datasethttps://github.com/HEP-EPN/FourTopsCMSOpenData/wiki/_new
Exactly one isolated electron of pT > 30 GeV | e + jets | One leptonic W decay
Veto additional lose electrons of pT > 15 GeV | e + jets | Keep channel orthogonal to dilepton dataset
At least 6 PF AK4 jets pT ≥ 30 GeV | both | High jet multiplicity in tttt signal events
At least 2 medium CSVv2 tagged jets (Jet_btagCSVV2 > 0.8) | both | High b-jet multiplicity in both tt and tttt

## Analyzer
*February - April 2023*

The analysis code for muons and electrons was executed, taking into account the event and trigger selection. The expected outcome consists of histograms representing the event selection. These notebooks can be found in the current Notebook folder. As for the CMS Publication, a few modifications have been made:

<ul>
  <li> The luminosity utilized for this analysis is 2256.38 $pb^{-1}$, which is the same as the value calculated for this particular dataset in the CMS Open Data Workshop 2022.
  <li> For the sake of simplicity in the analysis, only the "ttbar" and "tttt" channels are considered (for the muon+jets channel).
</ul>

#### Please note the following:
 - A basic understanding of Python, Coffea, and Awkward libraries is required. For further comprehension about Coffea, visit https://coffeateam.github.io/coffea/index.html.
 - The analysis code was executed in SWAN, a service provided by CERN. For more information, refer to: https://swan.web.cern.ch/swan/.
 - If you encounter difficulties understanding how the selection process works, we recommend printing the various arrays before and after the selections are applied.

In general, we strongly suggest participating in the CMS Open Data Workshop, as it serves as a valuable guide throughout the analysis. You can find more details here: https://cms-opendata-workshop.github.io/2022-08-01-cms-open-data-workshop/.

## BDT 
*May 2023*

Regarding the BDT (Boosted Decision Tree), our goal is to incorporate variables that can aid in creating a discriminant capable of distinguishing between the background (tt) and the tttt signal.

For the Single Lepton Event (Muon), the CMS publication highlights the key distinctions between tttt and tt production, primarily in terms of jet multiplicity and the number of b-jets. In tttt events, the decay can have up to ten hard jets, while tt events can have up to four hard jets. Consequently, the variable representing the number of reconstructed jets, $N_j$, can help discriminate between the background and signal.

On the other hand, b-jets that originate from the decay of top quarks tend to have higher values of transverse momentum ($p_T$). As a result, we can use a variable called $H_T^{b}$ to quantify the sum of the transverse momenta of the b-tagged jets, which will tend to have larger values for signal events compared to background events.

Jets with the highest transverse momentum values are referred to as leading jets, and their sources can vary depending on the event type. In background events, the four leading jets primarily originate from the decay of top quarks, while the other jets arise from other processes. Consequently, the HT (scalar sum of pt) of the four leading jets is expected to be relatively larger compared to the HT of the remaining jets in the event. This difference in the distribution of HT values can be exploited by using the ratio of the scalar sum of pt of the leading jets to the HT of the remaining jets in the event.

In summary, the following variables have been selected:

- Number of jets $N_j$-
- Number of bjets $N_{bj}$
- Scalar sum of the momenta of jets identified as b jets $H_T^{b}$.
- Ratio between the scalar sum of the transverse momenta (pT) of the four highest pT jets in the event and the HT of the remaining jets in the event $H_t^{rat}$.




