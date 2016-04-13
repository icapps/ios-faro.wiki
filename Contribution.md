1. Create a branch from develop and name it feature -> feature/issue
2. Commit often on your feature branch with code is inspired by [our experience principles](https://github.com/icapps/ios-air-rivet/wiki/Experience-Principles)
3. When done create a pull request to merge features to develop branch.
4. Enjoy!

# Deploy to cocoa pods 

Deployment to [cocoapods](https://cocoapods.org) is done from the master branch and by the project owner. 

If you are the project owner do the following:

1. Merge develop into master
2. Create tag with version number ex. `0.0.x`
3. Run `pod lib lint` int project root folder
4. push to master with all tags
5. Run `pod trunk push AirRivet.podspec` in project root folder
6. Enjoy! 