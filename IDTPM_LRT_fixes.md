# IDTPM LRT validation — workflow fixes

**Date:** 2026-12-03  
**Work area:** `/eos/user/j/jlai/idtpm_validation/{source,build}`  
**Environment:** `Athena,main,latest` nightly `2026-12-02T2100`, Athena 25.0.82, `x86_64-el9-gcc15-opt`  
**Input:** `/eos/user/p/piazza/forDavid/physval.AOD.root`, 100 events  
**Companion document:** [`IDTPM_binning_fixes.md`](IDTPM_binning_fixes.md) (non-LRT binning/content fixes and the open issues referenced below)

---

## 1. Summary

| # | Problem | Root cause | Status |
|---|---|---|---|
| 1 | LRT comparison failed (151 KS FAIL / 17 WARN) | IDTPM was run in standard mode and the converter silently dropped IDPVM's `SquirrelPlots/LRT` folder; DCube compared prompt-track IDTPM (η∈[−2.5, 2.5]) against LRT-mode IDPVM (η∈[−3, 3], truth η<3) | **Fixed** |
| 2 | 36 `*_vs_actualMu` KS failures after fix 1 | `physval_lrt.ntuple.root` was produced by an IDPVM release older than silicon µ-binning commit `9887e60008b`: silicon axes `[−0.5, 99.5]` instead of `[0, 100]` | **Fixed by regenerating the reference** |
| 3 | Non-LRT run had 2 WARN + 11 FAIL while the prompt analysis inside the LRT job had 0 WARN + 9 FAIL | `unlinkedAsFakes=false` / `plotHitsOnTracksExpert` had to be passed on the command line; the standalone non-LRT command did not pass `unlinkedAsFakes=true` | **Fixed: settings moved into the IDTPM JSON config** |

**Final DCube results (KS tests):**

| Comparison | OK | WARN | FAIL |
|---|---|---|---|
| Non-LRT | 251 | 0 | 9 |
| LRT total (both analyses) | 505 | 1 | 14 |
| — `TrkAnaOffl` (prompt tracks, LRT axes) | 251 | 0 | 9 |
| — `TrkAnaLRT` (`InDetLargeD0TrackParticles`) | 254 | 1 | 5 |

Before the fix the LRT comparison was 92 OK / 17 WARN / 151 FAIL (single prompt analysis, all LRT plots missing).

---

## 2. Root causes

### 2.1 LRT mode was never enabled

IDPVM with `--doLargeD0Tracks` does two things
([`InDetPhysValMonitoringConfig.py:36-45`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/python/InDetPhysValMonitoringConfig.py#L36),
[`InDetPhysValMonitoringConfig.py:382-397`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/python/InDetPhysValMonitoringConfig.py#L382)):

- it switches the histogram definitions to `InDetPVMPlotDefLRT.xml`, which is the Run 2 definition set with `ETA = 3.0` ([`InDetPVMPlotDefLRT.xml:7-14`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/InDetPVMPlotDefLRT.xml#L7));
- it schedules a second monitoring tool with `SubFolder = 'LRT/'` that reads `InDetLargeD0TrackParticles`.

The resulting ntuple therefore has **three** top-level folders:
`SquirrelPlots/Tracks` (prompt tracks, η∈[−3, 3]), `SquirrelPlots/Vertices`, and `SquirrelPlots/LRT` (LRT tracks, 4791 entries in this sample).

The converter saw no map for `SquirrelPlots/LRT/` and skipped it, and IDTPM was run without any LRT flag, so it filled only prompt-track plots with the default η∈[−2.5, 2.5] axes. DCube compared those against the LRT-mode `Tracks` folder, producing the 151 failures.

### 2.2 The LRT reference was stale

`physval_lrt.ntuple.root` used to be a symlink to
`/eos/user/p/piazza/forDavid/physval_lrt.ntuple.root`, produced with an IDPVM
release that predates commit `9887e60008b` (silicon hits-vs-µ moved to
`0…100`). Its silicon axes were `[−0.5, 99.5]`, while current IDTPM (and the
locally produced non-LRT reference) use `[0, 100]`, which caused all remaining
`*_vs_actualMu` failures (36 across the two analyses).

### 2.3 `unlinkedAsFakes` / expert plots belonged in the JSON

`InDetTrackPerfMonFlags.py:229-238` decides whether to use
`PlotsDefCommonValues_LRT.json` by inspecting the **analysis dictionaries read
from the JSON file**:

```python
# InDetTrackPerfMon/python/InDetTrackPerfMonFlags.py:229-238
if analysesDict:
    isLargeD0Job = any(trkAnaDict.get("doLargeD0Track", False) for trkAnaDict in analysesDict.values())
    if isLargeD0Job:
        # apply LRT Plot configuration globally
        if not flags.PhysVal.IDTPM.plotsCommonValuesFile:
            flags.PhysVal.IDTPM.plotsCommonValuesFile = "InDetTrackPerfMon/PlotsDefCommonValues_LRT.json"
        for trkAnaDict in analysesDict.values():
            trkAnaDict["doLargeD0Track"] = True
```

The `--commonTrkAnaFlags` overrides are applied later, per analysis
(`InDetTrackPerfMonFlags.py:257-261`), so `doLargeD0Track=true` passed only as
a common flag would **not** select the LRT plot configuration. Likewise
`plotHitsOnTracksExpert` and `unlinkedAsFakes` belong to the comparison
configuration and are now written into the JSON by the wrapper.

---

## 3. Code changes

### 3.1 `InDetTrackPerfMon/scripts/runIDTPM_Offl.py`

**New command-line option — line 39:**

```python
# runIDTPM_Offl.py:38-40
    myparser.add_argument( "--doTightPrimary", help="Also schedule trackAnalysis with TightPrimary offline selection", action="store_true", default=False )
    myparser.add_argument( "--doLargeD0Tracks", help="Also schedule trackAnalyses for LargeD0 (LRT) tracks, like runIDPVM.py --doLargeD0Tracks", action="store_true", default=False )
    # TODO - add here other flags for specific use cases
```

**Default JSON now contains the IDPVM-comparison settings — lines 48-60:**

```python
# runIDTPM_Offl.py:48-60
    ## default TrackAnalysis configuration
    ## these are the settings needed for comparisons with IDPVM, as in
    ## InDetPhysValMonitoring/share/test_ttbarPU40_reco_IDTPMvsIDPVM.json
    IDPTM_json_config = {
        "TrkAnaOffl" : {
            "enabled" : True,
            "TestType"  : "Offline",
            "RefType"   : "Truth",
            "MatchingType"  : "TruthMatch",
            "plotHitsOnTracksExpert" : True,
            "unlinkedAsFakes" : True
        }
    }
```

This replaces the previous default, which set `unlinkedAsFakes : False` with a
misleading comment (`unlinkedAsFakes=false is used for comparisons with
IDPVM…`). IDPVM fills the fake-rate plots for every selected reco track,
treating a track without a truth link as a fake; `false` made IDTPM skip those
tracks and produced 2 KS FAIL + 2 WARN on the fake-rate plots (see
[`IDTPM_binning_fixes.md`](IDTPM_binning_fixes.md) §3.2).

**LRT analysis block — lines 70-81:**

```python
# runIDTPM_Offl.py:70-81
    ## LRT configuration, mirroring the official IDTPM-vs-IDPVM comparison
    ## (InDetPhysValMonitoring/share/test_ttbarPU40_reco_IDTPMvsIDPVM.json):
    ## all analyses run with doLargeD0Track=true, so that the LRT plot
    ## configuration is selected (see InDetTrackPerfMonFlags.py), and the
    ## LargeD0 tracks get their own TrkAnaLRT analysis.
    if MyArgs.doLargeD0Tracks:
        log.debug( "Adding TrkAnaLRT and enabling doLargeD0Track" )
        for trkAnaDict in IDPTM_json_config.values():
            trkAnaDict["doLargeD0Track"] = True
        trkAnaDict = IDPTM_json_config["TrkAnaOffl"].copy()
        trkAnaDict["OfflineTrkKey"] = "InDetLargeD0TrackParticles"
        IDPTM_json_config.update( { "TrkAnaLRT" : trkAnaDict } )
```

With `--doLargeD0Tracks` the generated `IDTPMconfig.json` is exactly:

```json
{
    "TrkAnaOffl": {
        "enabled": true,
        "TestType": "Offline",
        "RefType": "Truth",
        "MatchingType": "TruthMatch",
        "plotHitsOnTracksExpert": true,
        "unlinkedAsFakes": true,
        "doLargeD0Track": true
    },
    "TrkAnaLRT": {
        "enabled": true,
        "TestType": "Offline",
        "RefType": "Truth",
        "MatchingType": "TruthMatch",
        "plotHitsOnTracksExpert": true,
        "unlinkedAsFakes": true,
        "doLargeD0Track": true,
        "OfflineTrkKey": "InDetLargeD0TrackParticles"
    }
}
```

The `doLargeD0Track` entries have two effects:

- global: LRT plot common values (`ETAMAX = 3.0`, see
  [`PlotsDefCommonValues_LRT.json`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/PlotsDefCommonValues_LRT.json)),
  selected at [`InDetTrackPerfMonFlags.py:234-235`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/python/InDetTrackPerfMonFlags.py#L234);
- per analysis: reco selection `maxAbsEta = 3.0`
  ([`InDetSelectionConfig.py:102-103`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/python/InDetSelectionConfig.py#L102))
  and truth selection `maxEta = 3.0`
  ([`InDetSelectionConfig.py:188-192`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/python/InDetSelectionConfig.py#L188)).

`TrkAnaOffl` keeps the default `OfflineTrkKey = InDetTrackParticles`, so it
reproduces the prompt-track part of the LRT reference (same 49 452 tracks,
η∈[−3, 3], 8 393 truth particles); `TrkAnaLRT` reproduces the
`SquirrelPlots/LRT` part (4 791 tracks, d0 RMS ≈ 10.4).

### 3.2 `InDetTrackPerfMon/scripts/IDPVMtoIDTPMConverter.py`

**New command-line option — line 19:**

```python
# IDPVMtoIDTPMConverter.py:18-20
parser.add_argument( "--doTightPrimary", help='also include tight-primary plots in map', action='store_true', default=False )
parser.add_argument( "--doLargeD0Tracks", help='also include LRT plots in map (use with runIDPVM.py --doLargeD0Tracks)', action='store_true', default=False )
# TODO - add here other flags for specific use cases
```

**Map expansion — lines 53-59:**

```python
# IDPVMtoIDTPMConverter.py:53-59
## Expand map to account for other track analyses
expandMap = []
if MyArgs.doTightPrimary : expandMap.append( { "IDPVMrepl" : "SquirrelPlots/TightPrimary/",
                                               "IDTPMrepl" : "TrkAnaOffl_TightPrimary" } )
if MyArgs.doLargeD0Tracks : expandMap.append( { "IDPVMrepl" : "SquirrelPlots/LRT/",
                                               "IDTPMrepl" : "TrkAnaLRT" } )
# TODO - add here corresponding lines for other flags for specific use cases
```

The existing expansion loop (`IDPVMtoIDTPMConverter.py:61-69`) then rewrites
the skeleton map keys `SquirrelPlots/…` → `SquirrelPlots/LRT/…` and the target
names `…/TrkAnaOffl/…` → `…/TrkAnaLRT/…` for tracks and vertices alike. The
`SquirrelPlots/LRT` folder contains exactly the same 464 histogram leaves as
`SquirrelPlots/Tracks`, so the whole skeleton map applies unchanged.

---

## 4. Regenerated LRT reference

The old reference is preserved untouched on disk and via the symlink
`build/physval_lrt.ntuple.piazza.root`. `build/physval_lrt.ntuple.root` is now
a regular local file produced with the same nightly as the non-LRT reference:

```bash
runIDPVM.py --filesInput "${AOD_FILE}" --maxEvents 100 \
  --outputFile physval_lrt.ntuple.root --doLargeD0Tracks | tee log_runIDPVM_lrt
```

Verification of the regenerated file:

| object | entries | axis |
|---|---|---|
| `SquirrelPlots/Tracks/Selected/Parameters/reco_eta` | 49 452 | [−3, 3] |
| `SquirrelPlots/LRT/Tracks/Selected/Parameters/reco_eta` | 4 791 | [−3, 3] |
| `SquirrelPlots/LRT/Tracks/Selected/Parameters/reco_d0` | 4 791 | mean −0.126, RMS 10.42 |
| `SquirrelPlots/Tracks/Selected/HitsOnTracks/nPixelHits_vs_mu` | 49 452 | [0, 100] |
| `SquirrelPlots/Tracks/Selected/HitsOnTracks/nTRTHits_vs_mu` | 49 355 | [−0.5, 99.5] |

The last two rows are the signature of the current silicon µ-binning
(`[0, 100]` for silicon, `[−0.5, 99.5]` for TRT); piazza's file had
`[−0.5, 99.5]` for both.

---

## 5. Updated workflow commands

Non-LRT (unchanged except that the comparison settings now come from the
wrapper's JSON — no `--commonTrkAnaFlags`):

```bash
runIDPVM.py --filesInput "${AOD_FILE}" --maxEvents 100 \
  --outputFile physval_tmp.ntuple.root | tee log_runIDPVM
IDPVMtoIDTPMConverter.py -i physval_tmp.ntuple.root -o physval_tmp.ntuple.IDTPMcnv.root
runIDTPM_Offl.py --inputFileNames "${AOD_FILE}" --outputFilePrefix idtpm --maxEvents 100
makeDcubeConfig.py -i physval_tmp.ntuple.IDTPMcnv.root -c config_dcube_cmp.xml
$ATLAS_LOCAL_ROOT/dcube/current/DCubeClient/python/dcube.py \
  -p -x "/eos/user/j/jlai/IDTPM/dcube_idtpm" --plotopts=ratio \
  -c config_dcube_cmp.xml -r physval_tmp.ntuple.IDTPMcnv.root \
  -R 'ref=IDPVM' -M 'mon=IDTPM' idtpm.HIST.root
```

LRT:

```bash
# reference (already regenerated; see §4)
runIDPVM.py --filesInput "${AOD_FILE}" --maxEvents 100 \
  --outputFile physval_lrt.ntuple.root --doLargeD0Tracks | tee log_runIDPVM_lrt

IDPVMtoIDTPMConverter.py -i physval_lrt.ntuple.root \
  -o physval_lrt.ntuple.IDTPMcnv.root --doLargeD0Tracks

runIDTPM_Offl.py --inputFileNames "${AOD_FILE}" --outputFilePrefix idtpm_lrt \
  --maxEvents 100 --doLargeD0Tracks

makeDcubeConfig.py -i physval_lrt.ntuple.IDTPMcnv.root -c config_dcube_cmp_lrt.xml
$ATLAS_LOCAL_ROOT/dcube/current/DCubeClient/python/dcube.py \
  -p -x "/eos/user/j/jlai/IDTPM/dcube_lrt" --plotopts=ratio \
  -c config_dcube_cmp_lrt.xml -r physval_lrt.ntuple.IDTPMcnv.root \
  -R 'ref=IDPVM' -M 'mon=IDTPM' idtpm_lrt.HIST.root
```

`--doLargeD0Tracks` is required in **both** the converter (to pick up
`SquirrelPlots/LRT`) and the IDTPM run (to produce `TrkAnaLRT` and the LRT
axes). Omitting it in the converter silently drops the LRT part; omitting it
in IDTPM silently ignores the LRT reference folder.

### 5.1 One-shot script

`run_validation.sh` in this directory runs both workflows in one go:

```bash
./run_validation.sh                 # both workflows, 100 events
./run_validation.sh --nonlrt-only
./run_validation.sh --lrt-only
./run_validation.sh --reuse-refs    # reuse existing physval_*.IDTPMcnv.root
./run_validation.sh --max-events 500 --aod /path/to/file.root
```

The script:

- sources `.asetup.save` by default for reproducibility
  (`USE_SAVED_ENV=0` falls back to `setupATLAS` + `asetup Athena,main,latest`);
- refuses to write `physval_lrt.ntuple.root` through a symlink: if the file is
  a symlink it is moved to `physval_lrt.ntuple.piazza.root` first;
- runs the two command sequences above and finishes with an OK/WARN/FAIL
  summary parsed from both `dcube.xml` files;
- tolerates DCube's non-zero exit status when KS failures remain.

Full script log: `run_validation.log`. Verified end-to-end on 2026-12-03:
`Non-LRT OK=251 WARN=0 FAIL=9`, `LRT OK=505 WARN=1 FAIL=14`.

---

## 6. Verification

### 6.1 DCube evolution

| Configuration | OK | WARN | FAIL |
|---|---|---|---|
| LRT before fixes (`dcube_lrt`, old outputs) | 92 | 17 | 151 |
| LRT after LRT-mode + converter fixes (stale ref) | 469 | 1 | 50 |
| LRT final (regenerated ref + JSON settings) | **505** | **1** | **14** |
| Non-LRT before JSON settings | 247 | 2 | 11 |
| Non-LRT final | **251** | **0** | **9** |

### 6.2 Residual failures (known, not LRT-specific)

- 11 φ-resolution plots — 7 in `TrkAnaOffl`, 4 in `TrkAnaLRT`
  (`pull_phi`, `resolution_phi_vs_truth_eta/pt`, `resmean_phi_vs_truth_pt`,
  `pullwidth_phi_vs_truth_eta/pt`, `pullmean_phi_vs_truth_pt`): IDTPM uses the
  4-vector `DeltaPhi`, IDPVM uses perigee φ —
  [`IDTPM_binning_fixes.md`](IDTPM_binning_fixes.md) §4.1.
- 1 `fakerate_vs_actualMu` FAIL (`TrkAnaOffl`) and the single WARN
  (`TrkAnaLRT`): IDPVM 26 bins vs IDTPM 100 bins, TEfficiency —
  [`IDTPM_binning_fixes.md`](IDTPM_binning_fixes.md) §4.2.
- 2 `offl_nVtx_vs_actualMu_2D` FAILs: transposed axes —
  [`IDTPM_binning_fixes.md`](IDTPM_binning_fixes.md) §4.3.
- 42 "monitored not found" (21 per analysis): TRT outlier plots,
  TRT region-split vs-µ plots, `eff_vs_truthMu` — the known IDTPM feature gaps
  listed in [`IDTPM_binning_fixes.md`](IDTPM_binning_fixes.md) §4.5.

---

## 7. Files in the build area

| File | Content |
|---|---|
| `physval_lrt.ntuple.root` | LRT IDPVM reference regenerated with the current nightly and `--doLargeD0Tracks` |
| `physval_lrt.ntuple.piazza.root` | symlink to the original `/eos/user/p/piazza/forDavid/physval_lrt.ntuple.root` (kept) |
| `physval_lrt.ntuple.IDTPMcnv.root` | converted LRT reference (`TrkAnaOffl` + `TrkAnaLRT`) |
| `idtpm_lrt.HIST.root` | IDTPM output (both analyses) |
| `IDTPMconfig.json` | JSON written by the last `runIDTPM_Offl.py --doLargeD0Tracks` call |
| `config_dcube_cmp_lrt.xml` | DCube configuration for the LRT comparison |
| `log_runIDPVM_lrt`, `log_runIDTPM_lrt`, `dcube_lrt.log` | LRT logs |
| `idtpm.HIST.root`, `config_dcube_cmp.xml`, `dcube_nonlrt.log` | refreshed non-LRT outputs |
| `run_validation.sh`, `run_validation.log` | one-shot script running both workflows (§5.1) and its full log |
| `/eos/user/j/jlai/IDTPM/dcube_idtpm`, `/eos/user/j/jlai/IDTPM/dcube_lrt` | published DCube outputs |

---

## 8. Notes

- Only Python scripts were changed in this round; Python files in the work
  area are symlinks into `source/`, so no rebuild is needed. The C++ changes
  from the earlier round (`PlotMgr.cxx`, `HitsOnTracksPlotsDef.json`,
  `TrackParametersHelper.h`) are still uncommitted as described in
  [`IDTPM_binning_fixes.md`](IDTPM_binning_fixes.md) §6; the build shortcut
  remains `gmake -j16 InDetTrackPerfMonLib/fast`.
- The official comparison configuration used as reference for the JSON is
  [`test_ttbarPU40_reco_IDTPMvsIDPVM.json`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/test_ttbarPU40_reco_IDTPMvsIDPVM.json) (lines 1-21).
- `physval.AOD.root` is still the symlink to piazza's input; nothing under
  `/eos/user/p/piazza` was modified.
