### Resources
* [Home Assistant - Automation Templating](https://www.home-assistant.io/docs/automation/templating/)
* [Home Assistant - Templating](https://www.home-assistant.io/docs/configuration/templating/)

### Split string 
```jinja
{% set string = "WDC_WD40AFRX-68N22N0_WD-W17K02E9YF5: 34" %}
{{ string | split(': ')[-1] }}
```