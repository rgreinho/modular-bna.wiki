- Python rewrite
  - Following the BNA mechanics guidelines.
  - Introducing the use of MyPy for static type checking in function signatures.
  - Enforce the rule: "when applicable the happy path must be tested in
    doctest".
  - => If successful, update the BNA Mechanics guidelines accordingly.
- Tool commands
  - Prepare
  - Import
  - Compute
  - Export
  - Run
    - Combination of all the previous steps
    - With or without managing docker-compose
    - Keep the simplicity: `bna run <country> <city> [<state> [<city_fips>]]`
      - US cities must specify the state and the city FIPS code.
        - How to get a US city FIPS code?
      - For non-US cities:
        - The FIPS code is always ignored and set to `0000000`.
        - The state is optional, and useful only if there are several cities
          with the same name in different parts of the country or to retrieve a specific (sub)region (it is used only
          to retrieve the boundary file and the region file).
    - Do we want to keep the ability to run the original BNA?
- Internals
  - Reorganize the API based on what was added during the modular BNA
    experiment.
  - Ensure the logic goes to the `core` package.
    - The CLI should be just a thin wrapper passing parameters to core functions
      and orchestrating them.
  - Create a dependency graph of the SQL scripts. This would allow us to batch
    them and run them asynchronously.
    - We know that the scripts must be run in order, but this order is not
      documented.
  - Use smart default values
    - Better let it fail than producing incorrect results.
  - The CLI must display user friendly error messages by default. If opted-in it
    should show the stack trace.
- Features
  - Cache downloads.
  - Use asyncio to run the SQL scripts against the DB.
  - Save the parameters that were used for the analysis.
    - Some sort of metadata to be added to the output.
  - Accurate execution time per city
    - Provide analysis costs
  - Improve logging
    - Use appropriate levels
  - Output uses calver
    - No more UUIDs!
  - Intrumentation/Profiling
- Documentation
  - Improve on the brokenspoke-analyzer documentation
  - Installation instructions must be crystal clear
    - This will be challenging due to the number of GIS tools involved
    - Multiplatform (understand Windows...) makes it even more difficult
- Testing
  - How to validate the results? We currently compare it to the existing BNA,
    but that assumes that the current BNA is the absolute truth. Besides that
    will hold true only until we add features.
- Packaging (local)
  - Python (wheel)
  - Docker
- Cloud
  - **HYPOTHETICAL ASSUMPTIONS**
    - 10000 hours of sequential tasks to compute all the cities.
    - Assume 2x speed up in async mode -> 5000 hours (**COMPLETELY
      HYPOTHETICAL**)
  - Think Fargate
    - [500 tasks simultaneouly](https://aws.amazon.com/about-aws/whats-new/2021/02/aws-fargate-increases-default-resource-count-service-quotas-to-1000/).
    - Pricing (as of July 2023 rounded up)
      - 1vCPU + 8GB of RAM -> $0.08/hr
      - 2vCPU + 8GB of RAM -> $0.12/hr
      - 2vCPU + 16GB of RAM -> $0.16/hr
      - 4vCPU + 8GB of RAM -> $0.20/hr
      - 4vCPU + 16GB of RAM -> $0.24/hr
    - Estimate examples
      - Server + single threaded sequential client (10000hr)
        - Server (1vCPUs/8GB) + Client (1vCPU/8GB) => $1600
      - Server + single threaded asynchronous client (5000hr)
        - Server (4vCPUs/8GB) + Client (1vCPU/8GB) => $1400
  - SQS (producer/consumer model)
- Research
  - Find a metric to estimate the compute time.
    - City population seems good for a start.
    - Maybe the size of the area or the miles of roads would could be used as
      well?
    - Or use the size of the clipped OSM file?
  - Think multithreaded for the compute part.
    - But given the BNA design, is it really useful? Knowing that the
      import/export parts MUST be sequential and single threaded anyway.
    - Also this would complexify the setup a lot! (if at all possible...)
  - Analysis should be ordered from the longest to the shortest (e.g Houston to
    Provincetown).
  - Make the process idempotent.
