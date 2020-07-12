***Draft

Readme syntax for buttons
Usage of issues
Commit standard + message
Wiki purpose
Workflow - CI testing etc
Bots - newsletter and stale
Projects
Sync with local config


```
<div align="center">
  <h4>
    <a href="https://travis-ci.org/jcallaghan/home-assistant-config"><img src="https://travis-ci.org/jcallaghan/home-assistant-config.svg?branch=master"/></a>
    <a href="https://github.com/jcallaghan/home-assistant-config/stargazers"><img src="https://img.shields.io/github/stars/jcallaghan/home-assistant-config.svg?style=plasticr"/></a>
    <a href="https://github.com/jcallaghan/home-assistant-config/commits/master"><img src="https://img.shields.io/github/last-commit/jcallaghan/home-assistant-config.svg?style=plasticr"/></a>
  </h4>
</div>






![Project Maintenance][maintenance-shield]
[![License][license-shield]](LICENSE.md)

[![GitHub Activity][commits-shield]][commits]
[![GitHub Last Commit][last-commit-shield]][commits]

[![Discord francophone][discord-shield]][discord]
[![Community Forum][forum-shield]][forum]


-

[commits-shield]: https://img.shields.io/github/commit-activity/y/jcallaghan/home-assistant-config
[commits]: https://github.com/jcallaghan/home-assistant-config/commits/master
[discord-shield]: https://img.shields.io/discord/542746125292273674?label=Discord%20jamescallaghan&logo=discord
[discord]: https://discord.gg/JeTFJzE$
[forum-shield]: https://img.shields.io/badge/community-forum-brightgreen.svg
[forum]: https://community.home-assistant.io/?u=jcallaghan
[last-commit-shield]: https://img.shields.io/github/last-commit/jcallaghan/home-assistant-config.svg
[license-shield]: https://img.shields.io/github/license/jcallaghan/home-assistant-config.svg
[maintenance-shield]: https://img.shields.io/maintenance/yes/2020.svg
[workflow-shield]: https://github.com/jcallaghan/home-assistant-config/workflows/Home%20Assistant%20Config/badge.svg
[workflow]: https://github.com/jcallaghan/home-assistant-config/actions
```


## Actions

### Label Commenter
I use a [GitHub action](https://github.com/marketplace/actions/label-commenter) to comment on my issues when certain labels are added. This is mainly to add documentation so I have all the information in one place.
1. Create a new personal access token and add it in as a secret within the repo.
2. Create a new workflow ```.github/workflows/label-commenter.yml```.
```yaml
# .github/workflows/label-commenter.yml

name: Label Commenter

on:
  issues:
    types:
      - labeled
      - unlabeled
  pull_request:
    types:
      - labeled
      - unlabeled

jobs:
  comment:
    runs-on: ubuntu-18.04
    steps:
      - uses: actions/checkout@v2
        with:
          ref: master

      - name: Label Commenter
        uses: peaceiris/actions-label-commenter@v1
        with:
          github_token: ${{ secrets.token }}
          # config_file: .github/label-commenter-config.yml
```
3. Then create a ```.github/label-commenter-config.yml``` configuration file which defines what actions happen when a tag is matched.
```yaml
labels:
  - name: "integration: utility_meter"
    labeled:
      issue:
        body: "#HomeAssistant ```utility_meter``` integration documentation - https://www.home-assistant.io/integrations/utility_meter/"
```