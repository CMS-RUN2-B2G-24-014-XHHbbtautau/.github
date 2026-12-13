# CMS Run 2: B2G-24-014, X → HH → bb̄τ⁺τ⁻ (boosted)

Code, configurations and results of the CMS search for heavy resonances X (spin-0 Radion, spin-2 Bulk Graviton, M_X = 1–4.5 TeV) decaying to two Higgs bosons in the bb̄τ⁺τ⁻ final state, using Run 2 UL data (2016–2018, 138 fb⁻¹).
HEPData record: [ins3112692](https://www.hepdata.net/record/ins3112692).

## Analysis chain

| Step | Repository | Contents |
|---|---|---|
| 0 | [customNanoAOD_HHbbtt](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/customNanoAOD_HHbbtt) | Custom NanoAOD: extra Tau, boostedTau, lepton and FatJet content (CMSSW_10_6_X) |
| 1–2, 4 | [FinalStateHHbbtt](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/FinalStateHHbbtt) | Skims, JEC/JER and MET corrections, event selection, fastMTT, Data/MC plots, Combine input shapes, HEPData inputs. **Its README documents the full chain.** |
| 3 | [ReweightNanoAOD](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/ReweightNanoAOD) | Event weights, scale factors and weight systematics (`WeightAndSystematics.py`) |
| 5 | [XHHbbtt_StatisticalAnalysis](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/XHHbbtt_StatisticalAnalysis) | Datacards, fits, impacts, asymptotic and Full CLs limits (`lxplus_FullCLs/`). Merged toys are in its [release](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/XHHbbtt_StatisticalAnalysis/releases) |
| 5 | [FullCLs_scripts_XHbbtautau](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/FullCLs_scripts_XHbbtautau) | Full CLs (toy) scripts. Used for the Graviton toys and Radion 1000/1200 GeV of the final result; the other Radion toys and all outputs are in XHHbbtt_StatisticalAnalysis `lxplus_FullCLs/` |
| 6 | [B2G-24-014_HEPData](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/B2G-24-014_HEPData) | Scripts that build the HEPData record. Official copy: [cms-b2g-hepdata/b2g-24-014](https://gitlab.cern.ch/cms-b2g-hepdata/b2g-24-014) (CERN GitLab) |

## Not on GitHub
- Ntuples (custom NanoAOD, skims, processed and weighted files): Wisconsin HDFS, `/hdfs/store/user/gparida/HHbbtt/`. Paths per step are in the FinalStateHHbbtt README.
- Full CLs per-job toy files (≈630k files, 9 GB) are not kept. Their merged form, one `final_merged.root` per mass point, is in the [XHHbbtt_StatisticalAnalysis release](https://github.com/CMS-RUN2-B2G-24-014-XHHbbtautau/XHHbbtt_StatisticalAnalysis/releases), which is enough to recompute the limits. The per-job files can be regenerated with step 1 of `lxplus_FullCLs/` (see that repo's README).
