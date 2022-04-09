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

![spellcheck releases as of 20220409 for proposal for sunset policy](https://user-images.githubusercontent.com/75423/162569572-4b01506e-0bda-469e-9d0a-b20987c76956.svg)


When the beta is _over_ the release schedule and sunset policy is expected to change. Releases will be less frequent and the requirement for availability will point to keeping release around will extend beyond the 365 days. So release announcement should communicate, the availability for earlier releases. Major releases could also be kept around for much longer if required and for supporting the users, even when backwards compatibility cannot be supported.

The figure outlines that all Docker images prior to version 0.13.0 should be removed from Docker image repository at DockerHub, which they have been. 0.13.0 is getting close to it's sunset, so the image data from DockerHub is quite interesting:

```shell
zsh> hub-tool tag ls jonasbn/github-action-spellcheck
TAG                                        DIGEST                                                                     STATUS      LAST UPDATE      LAST PUSHED    LAST PULLED    SIZE
jonasbn/github-action-spellcheck:latest    sha256:028dde3cc4e17ed07555e586f6cf6bef799c73ad624ec4e7890941178a4139d1    active      6 weeks ago      6 weeks        41 minutes     75.43MB
jonasbn/github-action-spellcheck:0.22.1    sha256:028dde3cc4e17ed07555e586f6cf6bef799c73ad624ec4e7890941178a4139d1    active      6 weeks ago      6 weeks        41 minutes     75.43MB
jonasbn/github-action-spellcheck:0.22.0    sha256:813d2531c98e264a8d7f9e959135862c60e63a2bc91a1ec03a52dfc9131dcf05    active      6 weeks ago      6 weeks        7 days         73.51MB
jonasbn/github-action-spellcheck:0.21.1    sha256:b7123a744b21b765aae6dea2a80d257bae9a9ac70c3e0da3b338422816e2225f    active      2 months ago     2 months       7 hours        73.36MB
jonasbn/github-action-spellcheck:0.21.0    sha256:2beb8ecab51f6b6e8db669a97435392387293c66665639a83d649db7fec28067    inactive    2 months ago     2 months       2 months       71.07MB
jonasbn/github-action-spellcheck:0.20.0    sha256:04d3dcdce998ee0e48e3509977ad96df9c8849871dddbe68383d4aa72c93e11f    active      3 months ago     3 months       8 hours        73.32MB
jonasbn/github-action-spellcheck:0.19.0    sha256:ef858650e00b2b8e16307c261f116f94fb152283383a247ca4043c932d4283cd    inactive    3 months ago     3 months       2 months       73.39MB
jonasbn/github-action-spellcheck:0.18.0    sha256:66d140eb83ff1d887f5c8201b221356651ce3fe4ce9f802cfdf8bd06cff5d8ff    inactive    5 months ago     5 months       3 months       72.34MB
jonasbn/github-action-spellcheck:0.17.0    sha256:07cec3e9217c214013c6ffce2dbc6c1af1290988da3131f821f46a802f4698a4    active      5 months ago     5 months       13 days        72.27MB
jonasbn/github-action-spellcheck:0.16.0    sha256:34704a9756b822a6a4ea47db0b4c7fa66a66ea560bfed04d501082441bd43af6    inactive    7 months ago     7 months       5 months       67.83MB
jonasbn/github-action-spellcheck:0.14.0    sha256:dc6c61976b7afef0372a6765af4f2ccba36e3f895f4fe00a457f2b421e454e4a    active      11 months ago    11 months      2 weeks        71.33MB
jonasbn/github-action-spellcheck:0.13.0    sha256:dc6c61976b7afef0372a6765af4f2ccba36e3f895f4fe00a457f2b421e454e4a    active      12 months ago    12 months      2 weeks        71.33MB
```

As you can see release 0.13.0 was just recently used, meaning GitHub repositories are presumably still point to this particular release