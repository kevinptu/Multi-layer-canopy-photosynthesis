# Multi-layer canopy photosynthesis

This interactive De Pury–Farquhar canopy model shows how incoming sunlight is shared by leaves at different heights and how that distribution affects canopy photosynthesis. Use the controls to explore the effects of solar angle, leaf angles, canopy density, diffuse light, and photosynthetic capacity.

## How the model works

1. **Build a canopy from light absorption and leaf angles.** The input fraction of absorbed photosynthetically active radiation (fAPAR) is used to infer total leaf area index (LAI) by inverting a radiation transmission calculation for overhead illumination. The model divides the canopy by cumulative leaf area from top to bottom. A depth-varying leaf-angle distribution controls how much leaf area the direct beam encounters.
2. **Track light through the layers.** Latitude, day of year, and pressure inform the solar geometry and clear-sky light calculation. The model splits incoming PAR into direct and diffuse light, tracks how the direct beam weakens with depth, and estimates absorbed light for sunlit and shaded leaves in each layer. With an angled sun and a mix of direct and diffuse light, the instantaneous absorbed fraction can differ from the fAPAR used to infer LAI.
3. **Translate absorbed light into carbon uptake.** Sunlit and shaded leaves respond to local absorbed PAR with a saturating light-response curve. The slope at low light represents quantum yield, and the upper limit represents photosynthetic capacity. The diurnal calculations hold layer capacity at its reference midday allocation, so changes through the day reflect changing illumination of an acclimated canopy. Integrating sunlit and shaded contributions over leaf area gives canopy-scale uptake.
4. **Compare layer and whole-canopy behavior.** The plots show the leaf-angle profile, light penetration, sunlit and shaded contributions, and photosynthetic responses during the day. Fitted light-response curves summarize the simulated behavior as single curves for comparison.

## Run and compare the variants

Open the [dynamic-transmission full-sweep model](dpf_multilayer_variable-MLA_full-sweep_dynamic-trans.html) in a browser. The pages load Chart.js from a CDN. Adjust one control at a time to see which part of the light or photosynthesis profile changes.

The four dedicated variants pair two choices. Dynamic transmission recomputes direct-beam attenuation as the sun angle changes. Fixed transmission holds beam attenuation at its midday reference during the sweep. The APAR and incident-PAR variants show the response against absorbed and incoming light, respectively.

| Light axis | Dynamic transmission | Fixed transmission |
|---|---|---|
| Absorbed PAR | [Open model](dpf_multilayer_variable-MLA_full-sweep_dynamic-trans_APAR.html) | [Open model](dpf_multilayer_variable-MLA_full-sweep_fixed-trans_APAR.html) |
| Incident PAR | [Open model](dpf_multilayer_variable-MLA_full-sweep_dynamic-trans_IncidentPAR.html) | [Open model](dpf_multilayer_variable-MLA_full-sweep_fixed-trans_IncidentPAR.html) |

These are simulations of canopy light interception and photosynthetic response under the selected assumptions. The response curves reflect the specified canopy and clear-sky illumination.
