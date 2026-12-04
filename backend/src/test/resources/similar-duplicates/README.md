# Similar Duplicate test fixtures

Each row of [cases.csv](cases.csv) is a separate assertion for the symmetric proximity rule in [issue 17](https://github.com/ikrysteq/gpx-manager/issues/17). Read `first` and `second` from [routes](routes), set the radius in metres and the minimum fraction of each Route, and compare the detector's answer with `expected_similar`. Two pairs appear at two settings so a test can exercise configuration changes.

The three-point elbow is a Track. Its seventeen-point re-export is a Route with the same two legs. The reversed loop starts and ends at the same point in both files. The 100 km line covers half of the 200 km line, which exercises both directions of the coverage test.

Two cases exercise the spatial prefilter. The shifted elbows have overlapping boxes and cross once, yet only about 3% of either Route is within 25 m of the other. The parallel lines have disjoint boxes and are 35 m apart, so they qualify when the radius increases to 50 m.

All ten GPX 1.1 files use artificial coordinates in the equatorial Pacific. They contain no recorded trips. The fixtures and CSV are distributed under the [included MIT license](LICENSE). The source includes a deterministic generator, a geometry check at three sample intervals, and an optional 1,000-route workload. [Pinned fixture source and reproduction instructions](https://github.com/topdstearns/OpenGeoToolkit/tree/e353aec5ea23691474aa05041f4dcb330d7856c7/fixtures/gpx-duplicates)
