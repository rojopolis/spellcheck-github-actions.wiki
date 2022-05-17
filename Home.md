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

[![](https://mermaid.ink/img/pako:eNqN1U1vozAQBuC_Yvm0K4UKDx8BbtVmPy6VVo12pZVycWDaohCIwESqqv73HUInJglebcTBIQ-vjD0Zv8m8KVBm8lnXxmxqQR9TmgrFuq87NOJn2xyaTlfiqWnF-oBVlb9gvhPfS_Oj34r73JRNPT5XaIPfmnavjRB_6OM9PHir1fhbhydIcShWTb7DVjwiBZemaV_Frw5H9ogV6g6Ff6fufPqenQYLAb5KPT_yIFgIVVxbmLfhnA3YhqMF3_PBU7M2ZBtZS7mJtZPX2vZlZfjdxsUzeBMZzUTGlLoQQRzd6Jh1fNaKrmReL1kvrR5fbU4nrJMPrTyfLkd2yjqdaqVcWs1pmNfKH8KzccAcaF0cXDFXU65SBwfmMOXgmkzAPLA8vFpF17bfH3VZ6W11W80hp4Y2NfJU4JhExDyyPHHzmHl8wR1VpZbMl2c-lJWjUFTCPJnywLH3KmVuN38oQ0dhAW8--FMOjnTgzQfefBhKC0InV8zVhDtWBrhWAGz6PyYDnA42HU5NapZzaUFg00PPT51cMT-nR85eQQqYw39wrkgI7WSoIpdTXlFH74z4RN3MDGX9WWTjrcsHaByM48u_xxddN3WZ0-HxG9uO7nSXszgOPWVoFMerFj8NlAu5RzpUyoJOqbchYCPNC-5xIzMaFrrdbeSmfifXH4Yj6GsxHCoye9JVhwupe9OsX-tcZqbtkdGq1M-t3n-o979ff70L)](https://mermaid.live/edit#pako:eNqN1U1vozAQBuC_Yvm0K4UKDx8BbtVmPy6VVo12pZVycWDaohCIwESqqv73HUInJglebcTBIQ-vjD0Zv8m8KVBm8lnXxmxqQR9TmgrFuq87NOJn2xyaTlfiqWnF-oBVlb9gvhPfS_Oj34r73JRNPT5XaIPfmnavjRB_6OM9PHir1fhbhydIcShWTb7DVjwiBZemaV_Frw5H9ogV6g6Ff6fufPqenQYLAb5KPT_yIFgIVVxbmLfhnA3YhqMF3_PBU7M2ZBtZS7mJtZPX2vZlZfjdxsUzeBMZzUTGlLoQQRzd6Jh1fNaKrmReL1kvrR5fbU4nrJMPrTyfLkd2yjqdaqVcWs1pmNfKH8KzccAcaF0cXDFXU65SBwfmMOXgmkzAPLA8vFpF17bfH3VZ6W11W80hp4Y2NfJU4JhExDyyPHHzmHl8wR1VpZbMl2c-lJWjUFTCPJnywLH3KmVuN38oQ0dhAW8--FMOjnTgzQfefBhKC0InV8zVhDtWBrhWAGz6PyYDnA42HU5NapZzaUFg00PPT51cMT-nR85eQQqYw39wrkgI7WSoIpdTXlFH74z4RN3MDGX9WWTjrcsHaByM48u_xxddN3WZ0-HxG9uO7nSXszgOPWVoFMerFj8NlAu5RzpUyoJOqbchYCPNC-5xIzMaFrrdbeSmfifXH4Yj6GsxHCoye9JVhwupe9OsX-tcZqbtkdGq1M-t3n-o979ff70L)
