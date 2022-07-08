Welcome to the spellcheck-github-actions wiki!

# Support for older versions

The Docker image is served from DockerHub. As new images are released and uploaded, older images are showing a decline in use, indicated by lack of downloads/pulls.

Images are currently deleted manually. If you are using an older version, this might cause you issues that require an update to your action configuration, [Dependabot](https://github.com/dependabot) or [Renovate](https://github.com/marketplace/renovate) can assist in maintenance and even automating this.

As noted the `latest` image is not regarded as _stable_, so relying on this image might cause other issues.

Currently a sunset policy and schedule has not been put in place and deletion of older versions/images has not been scheduled as such. If this causes any issues please open an issue with the issue tracker. 

## Sunset Policy

- Exact versions (`X.X.X`) are available for 365 days
- Canonical versions (`vX`) will be available _forever_

Exact versions during the beta (`0.X.X`) are expected to be available for 365 days. When the first stable version is made (`1.0.0`), the 365 day time frame might be revisited, depending on the release cycles. Do note this GitHub Action is still in beta.

- The canonical version `v0`, will always point to the latest beta release (`0.X.X`)
- The canonical version `v1`, will always point to the latest release in the `1.X.X` series
- `v2` to the latest stable release in the `2.X.X` series and so forth

Canonical versions (`vX`) are expected to be available forever or as long as a release is deemed useful and cohesive. If and when several major versions become available (`X.0.0`), older releases might be announced to be EOL.

- Exact versions are made available via the GitHub marketplace and updates can be handled directly via [Dependabot](https://github.com/features/security), [Renovate](https://github.com/marketplace/renovate) or manually
- Canonical versions are not explicitly made to the GitHub Marketplace and maintenance will be handled indirectly and automatically

Announcements will primarily be made in the [Discussion section](https://github.com/rojopolis/spellcheck-github-actions/discussions) of the repository.

[![](https://mermaid.ink/img/pako:eNqN1VtvmzAUB_CvYvlpk0KFD3feqmWXl0pTo02axIsDJy2qAxGYSFXV7z4TemKS4GmIB0N-_OXLif3Gy7ZCnvMn2WhdNMxcutYK2WZoetTsZ9ce2l4qtms7tjmgUuUzli_se61_DFt2X-q6babvKqnxW9vtpWbsj7m8hwdvvZ5-6_EETRyydVu-YMce0QTXuu1e2a8eJ_aICmWPzL8Td755zk-NFQNfZJ4feRCsmKiuLSzbcMkGZMPJgu_54IlFG5KNrDW5qbWzYW2HWmka2zR5Gm8io4XI2KSuWBBHNzomHZ-1MHe6rBPSidXT0JZ0Sjr90MLzze3Izkhncy2ES4slDcta-GN4PjWIg5kXBxfExZyLzMGBOMw5uDoTEA8sD52zKELioeWRJ4I5d1XJ_VHWSm7VbfFHlBrZ1PQqdcZj4vEFd1SVSIgnZz6WlWuIKfF0zgPH2ouMuF38sQwdhQW0-ODPOTjSgRYfaPFhLC0InVwQFzPumBmgWgGw6f_oDFA62HQ4bVKLnEoLApseen7m5IL4OT1y7hVGAXH4D06FC6HtjCncxMGpIiGyPLnaLpQ5AHrNPpnNT49l_Znl06vLD0w7mNqXf48vsmmbujRnzW_sevOmv-zFcdyCxn3leHUizAP5iu_RnEF1ZQ61tzGg4PoZ91jw3DQr3MlB6YIXzbuhw2E8tL5W4zHE851UPa64HHS7eW1KnutuQELrWj51cv-h3v8CCr_IyA)](https://mermaid.live/edit#pako:eNqN1VtvmzAUB_CvYvlpk0KFD3feqmWXl0pTo02axIsDJy2qAxGYSFXV7z4TemKS4GmIB0N-_OXLif3Gy7ZCnvMn2WhdNMxcutYK2WZoetTsZ9ce2l4qtms7tjmgUuUzli_se61_DFt2X-q6babvKqnxW9vtpWbsj7m8hwdvvZ5-6_EETRyydVu-YMce0QTXuu1e2a8eJ_aICmWPzL8Td755zk-NFQNfZJ4feRCsmKiuLSzbcMkGZMPJgu_54IlFG5KNrDW5qbWzYW2HWmka2zR5Gm8io4XI2KSuWBBHNzomHZ-1MHe6rBPSidXT0JZ0Sjr90MLzze3Izkhncy2ES4slDcta-GN4PjWIg5kXBxfExZyLzMGBOMw5uDoTEA8sD52zKELioeWRJ4I5d1XJ_VHWSm7VbfFHlBrZ1PQqdcZj4vEFd1SVSIgnZz6WlWuIKfF0zgPH2ouMuF38sQwdhQW0-ODPOTjSgRYfaPFhLC0InVwQFzPumBmgWgGw6f_oDFA62HQ4bVKLnEoLApseen7m5IL4OT1y7hVGAXH4D06FC6HtjCncxMGpIiGyPLnaLpQ5AHrNPpnNT49l_Znl06vLD0w7mNqXf48vsmmbujRnzW_sevOmv-zFcdyCxn3leHUizAP5iu_RnEF1ZQ61tzGg4PoZ91jw3DQr3MlB6YIXzbuhw2E8tL5W4zHE851UPa64HHS7eW1KnutuQELrWj51cv-h3v8CCr_IyA)
