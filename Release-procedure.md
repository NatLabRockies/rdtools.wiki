Once it is determined that a release is appropriate, follow these steps:
1. Initiate a pull request (PR) from the `development` branch into `master`.
1. During review of the PR ensure that all examples run as expected and produce the correct results, to achieve this with conda from the base directory:   
`conda create --name notebook_test python=3.6 pip`  
`source activate notebook_test`  
`pip install .`  
`pip install -r docs/notebook_requirements.txt`  
Then run the examples on the kernel associated with `notebook_test`.
1. If the the examples work, the travis-ci builds are passing and no other concerns are identified, merge the PR, and tag a new version.
1. Travis-ci should automatically deploy to pypi.
1. Update read the docs `stable` to point to the commit associated with the new release (only for stable releases)