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
zsh> hub-tool tag ls jonasbn/github-action-spellcheck --format json |jq -S --raw-output '.[] | [.Name, .LastPulled] | @tsv'
jonasbn/github-action-spellcheck:latest	2022-04-09T10:48:40.391059Z
jonasbn/github-action-spellcheck:0.22.1	2022-04-09T10:48:40.391059Z
jonasbn/github-action-spellcheck:0.22.0	2022-04-02T04:32:24.23222Z
jonasbn/github-action-spellcheck:0.21.1	2022-04-09T04:27:35.374985Z
jonasbn/github-action-spellcheck:0.21.0	2022-01-25T07:18:17.937951Z
jonasbn/github-action-spellcheck:0.20.0	2022-04-09T03:16:19.146975Z
jonasbn/github-action-spellcheck:0.19.0	2022-01-24T17:19:15.623017Z
jonasbn/github-action-spellcheck:0.18.0	2021-12-18T19:03:53.941591Z
jonasbn/github-action-spellcheck:0.17.0	2022-03-26T16:53:51.628996Z
jonasbn/github-action-spellcheck:0.16.0	2021-10-14T19:05:33.111348Z
jonasbn/github-action-spellcheck:0.14.0	2022-03-23T19:59:13.097328Z
jonasbn/github-action-spellcheck:0.13.0	2022-03-23T19:59:13.097328Z
```

As you can see release 0.13.0 was just recently used, meaning GitHub repositories are presumably still point to this particular release