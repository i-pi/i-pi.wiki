Making a release and publishing it on pypi should be relatively simple. 
There is a [release-pypi action](https://github.com/i-pi/i-pi/actions/workflows/release-pypi.yml)
that should automatically push the release artifacts to pypi every time a new tag is added 
(which happens when creating a release with a new version number from GH web). 

NB: the action fails when signing the packages, which however does not seem to bring 
noticeable problems. To be fixed one day.