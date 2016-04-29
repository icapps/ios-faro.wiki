1. Create a branch from develop and name it feature -> feature/issue
2. Commit often on your feature branch with code is inspired by [our experience principles](https://github.com/icapps/ios-air-rivet/wiki/Experience-Principles)
3. When done create a pull request to merge features to develop branch.
4. Enjoy!

# Deploy to cocoapods 

Deployment to [cocoapods](https://cocoapods.org) is done from the master branch and by the project owner. 

If you are the project owner do the following:

1. Checkout branch develop and in [AirRivet.podspec](https://github.com/icapps/ios-air-rivet/blob/master/AirRivet.podspec) update the `s.version = "0.0.X` 
2. Commit with message `version 0.0.X`
3. push to develop
4. Merge develop into master
5. Create tag with version number ex. `0.0.x` 
6. Run `pod lib lint` int project root folder
7. push to master with all tags
8. Run `pod trunk push AirRivet.podspec` in project root folder
9. Enjoy! 

An [issue](https://github.com/icapps/ios-air-rivet/issues/12) was created to automate this with fastlane.