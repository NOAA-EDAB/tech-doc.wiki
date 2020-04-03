## Continuous integration (CI)

### What is Travis CI?
[**Travis Continuous Integration**](https://travis-ci.org/) is a "continuous integration platform that supports the development process by automatically building and testing code changes, providing immediate feedback on the success of the change. Travis CI can also automate other parts of the development process by managing deployments and notifications." CI is traditionally used in software development but is deployed here to facilitate building the tech doc bookdown. 

Tech doc uses Travis CI to automatically update the technical documentation when a change is pushed to Github.

### How is Travis setup?
The [.travis.yml](https://github.com/NOAA-EDAB/tech-doc/blob/master/.travis.yml) configures the virtual machine that the document is built on. The virtual machine is set up using a Linux system using R as the programming language. 

### More resources
- [Documentation on Travis CI](https://docs.travis-ci.com/)  
- [Travis CI for r](https://docs.travis-ci.com/user/languages/r)
- [Beginners guide to Travis](https://juliasilge.com/blog/beginners-guide-to-travis/)
