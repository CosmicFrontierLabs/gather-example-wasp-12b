# Does ultraviolet absorption arrive before WASP-12b on every transit?

Gas outside a hot Jupiter's visible disk can absorb starlight before the planet crosses the star. Early Hubble observations of WASP-12b suggested just such a signal. Later observations recovered excess UV absorption during transit but found no compelling early ingress. We propose a repeatability test with a useful negative result: how large can a recurring pre-transit dip be?

![Illustrative observing sequence and predicted signals; simulated data.](thumbnail.png)

## What we would measure

Target the host WASP-12 and compare several crossings at the same optical orbital phase. The primary observable is the fractional loss of near-UV light in the 30 minutes immediately preceding optical first contact. A secondary result is the in-transit UV depth relative to a contemporaneous optical depth. A pre-transit dip alone would not identify the geometry or composition of escaping gas.

LASP would collect the wavelength regions together. Start with the previously observed Hubble intervals of 253.9–258.0, 265.5–269.6 and 277.0–281.1 nm. Precompute a single inverse-variance weighted broadband statistic using out-of-transit data; report the three bands separately as diagnostic measurements. Match the instrument response when comparing with archival spectra. We do not request line velocities or spatially resolved gas.

## Visits and supporting observations

Request three transit visits spanning at least two weeks. For each reserve approximately five hours elapsed, beginning at least 75 minutes before predicted first contact and ending at least 45 minutes after fourth contact. Add 90 minutes at matching spacecraft orbital phases away from planetary transit to test repeatable instrumental trends. Total requested elapsed target windows: 16.5 hours, before acquisition and calibration overhead. Predict contacts with an up-to-date orbital-decay ephemeris and its propagated uncertainty. Obtain contemporaneous optical timing, including a pre-transit baseline, from observers at multiple longitudes. Convert all times to BJD on the TDB scale.

Before scheduling, pass candidate visits through the actual visibility, Earth-occultation, bright-limb and pointing constraints. A transit visit counts toward the primary program only if it captures the early window and an independent baseline. If no such visits fit, defer the early-ingress experiment. Stitching unrelated partial crossings would undermine the repeatability test.

## Feasibility gate: a small signal on a faint UV target

Use archival calibrated flux, the measured LASP throughput and sky plus detector background to predict counts in each band and simulate 5-minute bins. The design benchmark is a 2% early deficit. In the ideal Poisson limit two equal-count independent windows need about 45,000 detected source photons **per window** for a three-sigma 2% difference. Background subtraction, correlated noise and baseline fitting increase the requirement. Test end to end by injecting a 2% deficit into synthetic visits with the real gaps and plausible pointing drift. Approve only if combined recovery is at least 90% at a 5% false-positive rate and there is useful power to compare individual visits. If this fails, do not spend three visits on an uninformative upper limit.

## Analysis, controls and release

Fit each visit with its own baseline, background, centroid trend and time uncertainty. Measure $d_{\rm pre}=1-F_{\rm pre}/F_{\rm base}$ and compare its sign and amplitude between visits. Use the control visit to test for a spacecraft-phase signal; repeat the extraction with an alternate aperture. Look for stellar flares, contaminating companions, wavelength shifts and changes in scattered light. Blind the early window while selecting quality cuts. Treat an optical timing discrepancy as a possible ephemeris error before interpreting a UV lead.

Claim repeatability only if the combined deficit excludes zero at three sigma, all three individual estimates have the same sign, and no one visit or alternate baseline removes the result. Otherwise report individual estimates, a combined interval conditional on a shared depth, and a 95% upper bound on recurring absorption. Publish spectra, optical comparison curves, exposure windows and injection/recovery notebooks. Citizen observers contributing optical curves can check whether an individual timing offset persists across sites.

## Sky position

The map marks WASP-12 at ICRS right ascension 97.636653° and declination +29.672295° (catalog position at epoch J2000.0). The host star and its transiting planet share this unresolved pointing. [SIMBAD catalog position](https://simbad.cds.unistra.fr/simbad/sim-id?Ident=WASP-12)

## Scientific starting points

- [Fossati et al., original near-UV transit measurements](https://doi.org/10.1088/2041-8205/714/2/L222)
- [Nichols et al., follow-up with a different early-ingress result](https://arxiv.org/abs/1502.07489)
- [NASA Exoplanet Archive: WASP-12 b and references for timing updates](https://exoplanetarchive.ipac.caltech.edu/overview/WASP-12%20b)
