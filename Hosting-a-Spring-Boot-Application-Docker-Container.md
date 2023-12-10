# Overview

This page aims to explore different options for hosting our FryRank application docker container. Since the primary focus of this project is not on dev-ops and we don't have a large dev team, resources and consideration should be made based on how much time and effort a solution is expected to take. Solutions that require less tooling to be built around the deployment and hosting process are preferable.

# Options

## Self-hosted

This is one of the first options we explored. Ultimately we were able to get the docker container hosted on a server to some degree, but we found over multiple sessions that we were running into miscellaneous issues that mostly centered around the server being unable to contact certain resources out of its immediate network and having issues with its VPN from time to time. While this is eventually solvable, it's probably not in our best interests to invest a lot of time and resources into figuring out the root causes since they probably deal more with system configuration issues more than issues with the FryRank application itself. Because of this, we have opted to shelve this option in favor for one with less configuration and setup time. It's possible to revisit this one day when we have a MVP up and running.

