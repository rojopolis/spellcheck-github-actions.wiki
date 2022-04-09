Welcome to the spellcheck-github-actions wiki!

# Support for older versions

The Docker image is served from DockerHub. As new images are released and uploaded, older images are showing a decline in use, indicated by lack of downloads/pulls.

Images are currently deleted manually. If you are using an older version, this might cause you issues that require an update to your action configuration, [Dependabot](https://github.com/dependabot) or [Renovate](https://github.com/marketplace/renovate) can assist in maintenance and even automating this.

As noted the `latest` image is not regarded as _stable_, so relying on this image might cause other issues.

Currently a sunset policy and schedule has not been put in place and deletion of older versions/images has not been scheduled as such. If this causes any issues please open an issue with the issue tracker. 

## Proposal for a Sunset Policy

This is a outline for a **proposal** for a sunset policy.

The life-cycle of the action can be divided into two sections:

- beta, indicated by [semantic version numbers](https://semver.org/) 0.X.X
- stable, indicated by major numbers being updated X.X.X

Currently the focus is on the beta versions, where releases, might be frequent, irregular and unpredictable. During the beta the idea is to have each release live for 365 days (a year), no matter how many releases are made. 

![spellcheck releases as of 20220315 for proposal for sunset policy](https://user-images.githubusercontent.com/75423/162568715-e497d119-6a17-469f-9c47-046a75739c68.svg)
![spellcheck releases as of 20220409 for proposal for sunset policy](https://user-images.githubusercontent.com/75423/162569572-4b01506e-0bda-469e-9d0a-b20987c76956.svg)


When the beta is _over_ the release schedule and sunset policy is expected to change. Releases will be less frequent and the requirement for availability will point to keeping release around will extend beyond the 365 days. So release announcement should communicate, the availability for earlier releases. Major releases could also be kept around for much longer if required and for supporting the users, even when backwards compatibility cannot be supported.

The figure outlines that all Docker images prior to version 0.13.0 should be removed from Docker image repository at DockerHub.