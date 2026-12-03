# IDTPM vs IDPVM comparison — mismatch diagnosis and fixes

**Date:** 2026-12-02  
**Branch:** `idtpm-binning-fixes` (includes IDPVM commit `9887e60008b`, "Fix mu bining for hits vs mu plots in IDPVM")  
**Environment:** `Athena,main,latest` nightly `2026-12-01T2100`, Athena 25.0.82, `x86_64-el9-gcc15-opt`  
**Input:** `/eos/user/p/piazza/forDavid/physval.AOD.root`, 100 events  
**Reference:** `physval_tmp.ntuple.IDTPMcnv.root` (IDPVM output converted with `IDPVMtoIDTPMConverter.py`)  
**Monitoring:** `idtpm_fixed3.HIST.root` (fixes applied, `plotHitsOnTracksExpert=true`), `idtpm_fixed4.HIST.root` (same + `unlinkedAsFakes=true`)

---

## 1. Summary

| # | Problem | Count in `bin_comparison.txt` | Root cause | Status |
|---|---|---|---|---|
| 1 | `*_vs_actualMu` axis mismatch | 11 | IDTPM used 100 bins −0.5…100 for all hit variables; IDPVM uses 0…100 for silicon and −0.5…99.5 for TRT | **Fixed** |
| 2 | `res*/pull*_vs_truth_pt` variable-bin mismatch | 28 | IDTPM computed log-linear edges in `float`; IDPVM computes in `double`, then stores `float` | **Fixed** |
| 3 | Expert η–φ profiles, φ axis | 5 | IDTPM used 80 φ bins instead of 160 | **Fixed** |
| 4 | `nInnerMostPixelSplitHits` content | 3 DCube KS fails | Wrong `xAOD` summary variable (all pixel split hits instead of innermost layer) | **Fixed** |
| 5 | Detailed hit plots missing in monitor | 57 of 78 | IDTPM gates them behind `plotHitsOnTracksExpert`, default `False` | **Fixed by run configuration** |
| — | TRT outlier plots (8) + TRT region-split vs-µ (12) | 20 | Not implemented in IDTPM | Open (feature gap) |
| — | `eff_vs_truthMu` | 1 | AOD has no `TruthPileupEvents`; IDTPM correctly does not book it | Open (artifact) |
| — | Remaining KS failures | 11 → 9 | 7 φ-resolution definition, 1 fake-rate binning, 1 transposed vertex 2D (+2 cured by `unlinkedAsFakes=true`) | Diagnosed below |

**Verified result:** axis mismatches for all matched objects **39 → 0** (TH1) and **1 hidden TEfficiency mismatch remains**; DCube `monitored not found` **78 → 21**, KS OK **190 → 251**.

---

## 2. Changes applied

### 2.1 Log-linear (variable) binning computed in `double`

IDPVM builds the pT bin edges in `double` and only then casts them to `float` for the histogram axis
([`logLinearBinning.cxx`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/src/logLinearBinning.cxx),
used at [`InDetPerfPlot_Resolution.cxx:115-118`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/src/InDetPerfPlot_Resolution.cxx#L115)).
IDTPM performed the whole log/exp/accumulation in `float`, which drifted by up to **1.0 × 10⁻³** at 1 TeV —
this was the cause of the 28 `MISMATCH` rows that the checker printed as identical `(49, 0.745, 1000) [var]`.

**File:** [`src/PlotMgr.cxx:464`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/src/PlotMgr.cxx#L464) (`getLogLinearBins`)

Before:
```cpp
  unsigned int asymVecSize = nBins + 1;
  std::vector<float> theBinning( asymVecSize, 0.);
  float logStart = std::log( absMin );
  float logDist = std::log( absMax ) - logStart;
  float logStep = logDist / (float) nBins;
  float thisLog{ logStart };
  for( float& thisBin : theBinning ) {
    thisBin = std::exp( thisLog );
    thisLog += logStep;
  }
```

After:
```cpp
  unsigned int asymVecSize = nBins + 1;
  std::vector<float> theBinning( asymVecSize, 0.);
  /// (the computation is done in double precision, as in IDPVM's
  /// logLinearBinning, and only the final edges are stored as floats)
  const double logStart = std::log( static_cast<double>( absMin ) );
  const double logDist = std::log( static_cast<double>( absMax ) ) - logStart;
  const double logStep = logDist / static_cast<double>( nBins );
  double thisLog{ logStart };
  for( float& thisBin : theBinning ) {
    thisBin = static_cast<float>( std::exp( thisLog ) );
    thisLog += logStep;
  }
```

**Verification:** maximum edge difference vs IDPVM is now `2.38e-7` (one float ulp) instead of `1.0e-3`;
all `_vs_truth_pt` histograms pass the 1e-6 comparison tolerance.

### 2.2 Actual-µ axis binning for hits-on-tracks

IDPVM commit `9887e60008b` changed the silicon hits-vs-µ plots to `&EXPMU;` bins, `0…&EXPMU;`
(100 bins, 0…100 in Run 2), while the TRT plots remain `100` bins, `−0.5…99.5`
([`InDetPVMPlotDefCommon.xml:69`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/InDetPVMPlotDefCommon.xml#L69),
[`InDetPVMPlotDefCommon_Run2.xml:241`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/InDetPVMPlotDefCommon_Run2.xml#L241)).
IDTPM used `$EXPMUMIN = −0.5` / `$EXPMUHITSMAX = 100` / `$EXPMUMAX = 100`, i.e. **100 bins −0.5…100**
(width 1.005) for every variable, producing all 11 `MISMATCH` rows (`100, 0, 100` vs `100, -0.5, 100`;
TRT `100, -0.5, 99.5` vs `100, -0.5, 100`).

**File:** [`data/HitsOnTracksPlotsDef.json`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/HitsOnTracksPlotsDef.json)

All silicon (pixel/SCT, including expert plots) vs-µ definitions, e.g.
[line 582](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/HitsOnTracksPlotsDef.json#L582):

Before:
```json
"xAxis" : { "title" : "Actual <#mu>", "nBins" : "$NMUBINS", "low" : "$EXPMUMIN", "high" : "$EXPMUHITSMAX" },
```
After:
```json
"xAxis" : { "title" : "Actual <#mu>", "nBins" : "$NMUBINS", "low" : "0.0", "high" : "$EXPMUMAX" },
```

The six TRT vs-µ definitions, e.g.
[`nTRTHits_vs_actualMu` line 617](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/HitsOnTracksPlotsDef.json#L617),
[`nTRTHitsXe/Ar` lines 622/627](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/HitsOnTracksPlotsDef.json#L622),
[`nTRTHighThresholdHitsXe/Ar` lines 637/642](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/HitsOnTracksPlotsDef.json#L637):

Before:
```json
"xAxis" : { "title" : "Actual <#mu>", "nBins" : "$NMUBINS", "low" : "$EXPMUMIN", "high" : "$EXPMUHITSMAX" },
```
After:
```json
"xAxis" : { "title" : "Actual <#mu>", "nBins" : "$NMUBINS", "low" : "-0.5", "high" : "99.5" },
```

### 2.3 Expert η–φ profile φ binning

Five expert `TProfile2D` plots (`nExpectedInnerMostPixelHits`, `nExpectedNextToInnerMostPixelHits`,
`nPixelDeadSensors`, `nSCTDeadSensors`, `nSCTDoubleHoles`) had 160 η bins but **80** φ bins, while IDPVM
uses 160 for both ([`InDetPVMPlotDefCommon.xml`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/InDetPVMPlotDefCommon.xml),
`_vs_etaphi` definitions). Example at
[`HitsOnTracksPlotsDef.json:2252`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/HitsOnTracksPlotsDef.json#L2252).

Before:
```json
"xAxis" : { "title" : "$TRK2TYPE #eta", "nBins" : "160", "low" : "-$ETAMAX", "high" : "+$ETAMAX" },
"yAxis" : { "title" : "$TRK2TYPE #phi", "nBins" : "80",  "low" : "-$EXTPI",  "high" : "$EXTPI" },
```
After:
```json
"xAxis" : { "title" : "$TRK2TYPE #eta", "nBins" : "160", "low" : "-$ETAMAX", "high" : "+$ETAMAX" },
"yAxis" : { "title" : "$TRK2TYPE #phi", "nBins" : "160", "low" : "-$EXTPI",  "high" : "$EXTPI" },
```

### 2.4 `nInnerMostPixelSplitHits` used the wrong summary variable

After enabling the expert plots, DCube reported three new KS failures on
`offl_nInnerMostPixelSplitHits*`. The 1D distribution had mean `0.006` vs IDPVM's `0.003` — exactly the
all-pixel split-hit rate. The accessor read `xAOD::numberOfPixelSplitHits` (used correctly by
`getNPixelSplitHits`) instead of `xAOD::numberOfInnermostPixelLayerSplitHits`, which is what IDPVM uses at
[`InDetPerfPlot_Hits.cxx:467`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/src/InDetPerfPlot_Hits.cxx#L467).

**File:** [`src/TrackParametersHelper.h:526`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/src/TrackParametersHelper.h#L526)

Before:
```cpp
    return p.summaryValue( iInnerMostPixelSplitHits, xAOD::numberOfPixelSplitHits ) ?
```
After:
```cpp
    return p.summaryValue( iInnerMostPixelSplitHits, xAOD::numberOfInnermostPixelLayerSplitHits ) ?
```

**Verification:** `offl_nInnerMostPixelSplitHits` mean is now `0.00275` in both files (was `0.006` vs `0.00275`).

---

## 3. Run-configuration requirements

### 3.1 `plotHitsOnTracksExpert=true`

57 of the 78 `monitored not found` histograms were IDPVM's detailed hit plots
(`nPixelOutliers`, `nExpected*`, `nPixelContribLayers`, `nPixelGangedHits`, …). IDTPM books these only when
`plotHitsOnTracksExpert` is enabled; the flag default is `False` at
[`InDetTrackPerfMonFlags.py:170`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/python/InDetTrackPerfMonFlags.py#L170),
while the official IDTPM-vs-IDPVM comparison configuration sets it to `true` at
[`test_ttbarPU40_reco_IDTPMvsIDPVM.json:7`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/test_ttbarPU40_reco_IDTPMvsIDPVM.json#L7).
Run with:

```bash
runIDTPM_Offl.py --inputFileNames "${AOD_FILE}" --outputFilePrefix idtpm \
  --maxEvents 100 --commonTrkAnaFlags plotHitsOnTracksExpert=true
```

Result: missing-in-monitor count 78 → 21.

### 3.2 `unlinkedAsFakes=true` (fixes fake-rate vs η/φ and the two WARNs)

IDPVM fills the fake-rate efficiency for **every** selected reco track and treats a track whose matching
probability is NaN (i.e. no truth link) as a fake:

```cpp
// InDetPhysValMonitoring/src/InDetPhysValMonitoringTool.cxx:508-511
const bool isFake = not std::isnan(prob) ? (prob < m_lowProb) : true;
...
m_monPlots->fillFakeRate(*thisTrack, isFake, puEvents, beamSpotWeight);
```

IDTPM, with `unlinkedAsFakes=false`, skips unlinked tracks entirely from the fake-rate plots:

```cpp
// InDetTrackPerfMon/src/TrackAnalysisPlotsMgr.cxx:382-383
bool doFakes = m_trkAnaDefSvc->unlinkedAsFakes() ? true : not isUnlinked;
if( doFakes and m_plots_fakeRate ) {
```

The comment in
[`runIDTPM_Offl.py:55`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/scripts/runIDTPM_Offl.py#L55)
("`unlinkedAsFakes=false` is used for comparisons with IDPVM") is misleading: the official comparison JSON
uses `true` ([line 8](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/test_ttbarPU40_reco_IDTPMvsIDPVM.json#L8)).

Evidence: with `false`, the fake-rate denominator is ~7 400 tracks vs IDPVM's 49 452; with `true` it is
**48 842**; `fakerate_vs_offl_eta` and `fakerate_vs_offl_phi` go from KS `FAIL (p=0.000)` to **OK**, and the
two WARNs (`vs_pt`, `vs_d0`) disappear. DCube: KS OK 247 → **251**, WARN 2 → **0**, FAIL 11 → **9**.

---

## 4. Remaining DCube failures — root causes

With the fixes above and `--commonTrkAnaFlags plotHitsOnTracksExpert=true unlinkedAsFakes=true`, DCube
reports **9 KS failures** (11 with the original `unlinkedAsFakes=false`). None is an unreported binning
problem: a full axis audit of all 281 reference objects (TH1, TH2, TProfile **and TEfficiency**) found
exactly one remaining axis mismatch, item 4.2 below.

### 4.1 φ-resolution family — 7 KS failures (definition difference)

`pull_phi`, `resolution_phi_vs_truth_eta`, `resolution_phi_vs_truth_pt`, `resmean_phi_vs_truth_pt`,
`pullwidth_phi_vs_truth_eta`, `pullwidth_phi_vs_truth_pt`, `pullmean_phi_vs_truth_pt`.

- IDTPM replaces the φ residual with the **4-vector** angular difference:
  ```cpp
  // InDetTrackPerfMon/src/plots/ResolutionPlots.cxx:100
  if( i==PHI ) residual = deltaPhi( ptest, pref ); // angular difference
  // InDetTrackPerfMon/src/TrackParametersHelper.h:237-239
  inline float deltaPhi( const U1& p1, const U2& p2 ) {
    return p1.p4().DeltaPhi( p2.p4() );
  }
  ```
- IDPVM uses the **perigee** φ of the track and of the truth particle:
  ```cpp
  // InDetPhysValMonitoring/src/InDetPerfPlot_Resolution.cxx:385
  if(iparam==PHI) m_resP[iparam] = xAOD::P4Helpers::deltaPhi(m_trkP[iparam], m_truetrkP[iparam]);
  ```
  where `m_truetrkP[PHI]` is read from the truth particle's perigee-φ decoration
  (`m_paramProp` at [`InDetPerfPlot_Resolution.h:79`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/src/InDetPerfPlot_Resolution.h#L79)).

For truth particles produced away from the perigee (secondaries, conversions), the production-vertex
direction used by `p4()` differs from the perigee direction by the bending angle between production and
closest approach. This is pT- and η-dependent, which is why the **inclusive** `res_phi` passes while the
**profile** plots fail, and why d0/z0/θ/q/p plots agree exactly.

Evidence:
- `pullwidth_phi_vs_truth_pt`: IDPVM ≈ 0.97–0.99, IDTPM ≈ 1.6–1.8 in the affected pT bins.
- `resolution_phi_vs_truth_pt`: IDTPM ~30–50 % larger in the same bins.
- `resolution_d0_vs_truth_pt`: bin-by-bin **identical** (difference 0), so truth matching is not the cause.

**Suggested fix:** use the perigee values already computed in `getTrackParameters`, with wrapping, e.g.
`residual = wrapToPi( testP[PHI] - refP[PHI] )` instead of `deltaPhi(ptest, pref)`.

### 4.2 `fakerate_vs_actualMu` — 1 KS failure (hidden binning mismatch)

A TEfficiency, so it was invisible to `check_bins.py`, which only collects objects inheriting from `TH1`:

| | bins | range |
|---|---|---|
| IDPVM `fakerate_vs_mu` ([XML:1083-1084](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/share/InDetPVMPlotDefCommon.xml#L1083), `NmuBINS=26`) | **26** | 0…100 |
| IDTPM `fakerate_vs_actualMu` ([`FakeRatePlotsDef.json`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/FakeRatePlotsDef.json), `$NMUBINS=100`) | **100** | 0…100 |

This is why DCube reports 4 non-empty points for the reference and 11 for the monitor, and KS
`p=0.017`. It is a genuine remaining binning mismatch.

**Suggested fix:** give `fakerate_vs_actualMu` a 26-bin, 0…100 axis. Note that a shared
`$NmuBINS` placeholder does not currently exist in the IDTPM common-values files, and the ITk DTD does not
define `NmuBINS`, so this needs a per-configuration decision.

### 4.3 `offl_nVtx_vs_actualMu_2D` — 1 KS failure (transposed axes)

Both histograms have 100×100 bins, 0…100 on each axis, so the axis checker cannot see the problem — but the
axes are swapped:

| | X axis | Y axis | fill call |
|---|---|---|---|
| IDPVM `vx_n_vs_actualMu` | `N vertices` | `Truth #mu` | `fillHisto(m_vx_n_vs_actualMu, nGoodVertices, actualMu, weight)` ([InDetPerfPlot_VerticesVsMu.cxx:45](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/src/InDetPerfPlot_VerticesVsMu.cxx#L45)) |
| IDTPM `offl_nVtx_vs_actualMu_2D` | `Actual <#mu>` | `N. Offline vertex` | `fill( m_nVtx_vs_actualMu_2D, actualMu, nVertices, weight )` ([VertexParametersPlots.cxx:195](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/src/plots/VertexParametersPlots.cxx#L195)) |

Evidence: mean of the X variable is 24.0 in the reference (mean number of vertices) but 38.7 in the
monitor (mean actual µ of this sample).

**Options:** (a) swap the axes of the IDTPM TH2 definition and its fill order — note this would make the 2D
transposed relative to the IDTPM 1D TProfile, which keeps x = µ; (b) special-case a transpose in
`IDPVMtoIDTPMConverter.py`; (c) drop this histogram from
[`IDPVM_to_IDTPM_map_skeleton.txt`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/IDPVM_to_IDTPM_map_skeleton.txt).

### 4.4 The two additional fake-rate failures with `unlinkedAsFakes=false`

`fakerate_vs_offl_eta` and `fakerate_vs_offl_phi` (KS `p=0.000`) plus WARNs on `vs_pt`/`vs_d0` are caused by
the different fake-rate population described in §3.2. They are cured by `unlinkedAsFakes=true`.

### 4.5 The 21 `monitored not found` objects (not KS tests)

- **8 TRT outlier plots** (`nTRTOutliers`, `nTRTHighThresholdOutliers` families): IDTPM hard-codes
  `m_NRUN3HITPARAMS = NRUN3HITPARAMSBASE`, with `TODO - add expert plots also for Run3` at
  [`HitsOnTracksPlots.cxx:30-32`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/src/plots/HitsOnTracksPlots.cxx#L30)
  and [lines 50-52](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/src/plots/HitsOnTracksPlots.cxx#L50).
- **12 TRT region-split vs-µ plots** (`_central`, `_ECsideA`, `_ECsideC` for TRT Xe/Ar and high-threshold
  Xe/Ar): IDPVM fills them with `eta < -1` / `eta < 1` / else at
  [`InDetPerfPlot_Hits.cxx:339-355`](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/src/InDetPerfPlot_Hits.cxx#L339)
  and [393-405](../source/InnerDetector/InDetValidation/InDetPhysValMonitoring/src/InDetPerfPlot_Hits.cxx#L393);
  IDTPM has only the generic profiles.
- **`eff_vs_truthMu`**: this AOD has no `TruthPileupEvents`, so `hasFullPileupTruth=false` and IDTPM does not
  book truth-µ plots. IDPVM books it anyway and puts all 7430 entries in the first bin (µ=0), so the object
  carries no information for this sample. It can be dropped from the map for AODs without pile-up truth.

---

## 5. Verification

### 5.1 Axis comparison

| Configuration | OK | MISMATCH | NOT_IN_MON | NOT_IN_REF |
|---|---|---|---|---|
| Original (`idtpm.HIST.root`) | 150 | 39 | 77 | 313 |
| Fixes + expert plots (`idtpm_fixed3.HIST.root`) | 246 | **0** | 20 | 421 |
| Full audit incl. TEfficiency (`idtpm_fixed4.HIST.root`) | 259 | **1** (`fakerate_vs_actualMu`) | 21 | — |

`NOT_IN_REF` grows because enabling the expert plots adds many IDTPM-only histograms (3D profiles,
helper/residual plots, endcap hits in Run2, multiplicity extras) that IDPVM Run2 does not produce.

### 5.2 DCube (`config_dcube_cmp.xml`, 281 objects)

| Metric | Original | After fixes + expert | + `unlinkedAsFakes=true` |
|---|---|---|---|
| monitored not found | 78 | 21 | 21 |
| KS OK | 190 | 247 | **251** |
| KS WARN | 2 | 2 | **0** |
| KS FAIL | 13 | 11 | **9** |

DCube output directories: `/eos/user/j/jlai/www/dcube_idtpm_fixed3` and `/eos/user/j/jlai/www/dcube_idtpm_fixed4`.

---

## 6. Files changed

| File | Change |
|---|---|
| [`src/PlotMgr.cxx`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/src/PlotMgr.cxx#L464) | `getLogLinearBins` computed in `double` |
| [`data/HitsOnTracksPlotsDef.json`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/data/HitsOnTracksPlotsDef.json) | Silicon vs-µ 0…100; TRT vs-µ −0.5…99.5; five expert η–φ profiles 160 φ bins |
| [`src/TrackParametersHelper.h`](../source/InnerDetector/InDetValidation/InDetTrackPerfMon/src/TrackParametersHelper.h#L526) | `getNInnerMostPixelSplitHits` reads `numberOfInnermostPixelLayerSplitHits` |

The changes are uncommitted on branch `idtpm-binning-fixes` in the Athena work area
(`/eos/user/j/jlai/idtpm_validation/source`).

## 7. Reproduction recipe

```bash
cd /eos/user/j/jlai/idtpm_validation/build
setupATLAS
asetup Athena,main,latest
source */setup.sh

AOD_FILE="/eos/user/p/piazza/forDavid/physval.AOD.root"

runIDPVM.py --filesInput "${AOD_FILE}" --maxEvents 100 --outputFile physval_tmp.ntuple.root | tee log_runIDPVM
IDPVMtoIDTPMConverter.py -i physval_tmp.ntuple.root -o physval_tmp.ntuple.IDTPMcnv.root

runIDTPM_Offl.py --inputFileNames "${AOD_FILE}" --outputFilePrefix idtpm \
  --maxEvents 100 \
  --commonTrkAnaFlags plotHitsOnTracksExpert=true unlinkedAsFakes=true

makeDcubeConfig.py -i physval_tmp.ntuple.IDTPMcnv.root -c config_dcube_cmp.xml
$ATLAS_LOCAL_ROOT/dcube/current/DCubeClient/python/dcube.py \
  -p -x "/eos/user/j/jlai/www/dcube_idtpm" --plotopts=ratio \
  -c config_dcube_cmp.xml \
  -r physval_tmp.ntuple.IDTPMcnv.root \
  -R 'ref=IDPVM' -M 'mon=IDTPM' \
  idtpm.HIST.root
```

**Build note:** `cmake --build . --target InDetTrackPerfMonLib` can wedge in `VerifyGlobs.cmake` on EOS
FUSE; `gmake -j16 InDetTrackPerfMonLib/fast` skips the glob re-check and builds/links the library directly.

**Checker note:** `check_bins.py` only compares objects inheriting from `TH1`, so `TEfficiency` axes are
silently skipped — this is how the 26-vs-100-bin `fakerate_vs_actualMu` mismatch escaped the first report.
