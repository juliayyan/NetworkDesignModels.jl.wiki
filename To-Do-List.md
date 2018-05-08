# Data Generation
- [ ] OD matrices for whole day and whole network
    - [x] **maximum entropy** @yeesian
        - [x] [generate turnstile data for buses](https://github.com/yeesian/MitsubishiNotebooks/pull/31/commits/59d96891c351e689bda58b2884e6108df87b09ed)
        - [x] [collate all turnstile data into a single network](https://github.com/yeesian/MitsubishiNotebooks/commit/1bee5784598767057718d362dfa72df02d6f5a8e)
        - [x] [compute proportion values based on apc data](https://github.com/juliayyan/TransitNetworks.jl/pull/7/commits/fbc9245ddfe79652df19f5ac4fdb76b7368d40a9)
    - [x] **physical properties** @juliayyan
        - [x] check if new formulation is faster (it's not)
        - [x] generate OD matrices for top 315 stations 
        - [ ] generate line-level OD matrices
- [ ] utility weights for different commute-routes
- [ ] commuter path generation @yeesian
- [x] [**more service lines** (extra GTFS files for extra lines)](https://github.com/yeesian/MitsubishiNotebooks/commit/1bee5784598767057718d362dfa72df02d6f5a8e) @yeesian
- [ ] heuristic generation of more service lines that MBTA hasn't considered

# Model Improvements
- [ ] key vs. non-key bus routes decision @juliayyan
- [ ] coverage constraints
- [ ] adding walking edges (substitutable stations)
- [ ] time periods of early-morning, main-day, late-night -- don't want network to change too drastically between them

# Computational Experiments
- [ ] budget
- [ ] variation in network by time of day
- [ ] ["the price of continuity"](https://github.com/yeesian/MitsubishiNotebooks/blob/continuity/notebooks/9b-julia-continuity.ipynb) 
- [ ] "the price of coverage" (yeesian: I forgot what we meant by this) (julia: how does adding coverage constraints impact the objective function of ridership.  will go down bc we're adding constraints, but by how much?)
   - [ ] are coverage constraints feasible? if not feasible, how to edit so feasible?
   - [ ] are coverage constraints binding?
   - [ ] how does coverage compare between low- vs. high-income tracts as budget changes?


# Writing
- [ ] lit review @juliayyan