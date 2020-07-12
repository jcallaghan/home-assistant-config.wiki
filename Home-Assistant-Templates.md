### Resources
* [Home Assistant - Automation Templating](https://www.home-assistant.io/docs/automation/templating/)
* [Home Assistant - Templating](https://www.home-assistant.io/docs/configuration/templating/)



# System

Count your entities.
```yaml
{{ states | length }} 
```
![](https://user-images.githubusercontent.com/7449908/81469795-f35dcf00-91de-11ea-962a-aea306551348.png)

Count your automations.
```yaml
{{ states.automation | list | count }}
```

# Automations

## Time
Convert UNIX timestamp to local time
```yaml
{{ (as_timestamp(state_attr('calendar.name','start_time')) - 18000) | timestamp_local }}
```

Get the time an automation was last triggered.
```yaml
{{ as_timestamp(state_attr('automation.name','last_triggered')) | timestamp_custom('%H:%M') }}
```

Timestamp.
```yaml
{{ now().strftime("%H:%M:%S")  }}
```

[Wait](https://www.home-assistant.io/docs/scripts/#wait) template.
```yaml
  wait_template: "{{ is_state('binary_sensor.window_door_sensor', 'on') }}"
  timeout: '00:30:00'
  continue_on_timeout: 'false'
```

## String
Expanding groups.
```yaml
    - service: script.say
      data_template:
        message: >
          {% set count = expand('group.occupancy') | count %}
          {% set person = expand('group.occupancy') | map(attribute='name') | join(' and ') %}
          {% if count == 1 %}
          {% set phrases = ["Hello! " ~ person+" is arrived home "] %}
          {% else %}
          {% set phrases = ["Hello. Nice to see you back home my lords"] %}
          {% endif %}
          {{ phrases | random}}
```

Split strings
```yaml
{% set string = "WDC_WD40AFRX-68N22N0_WD-W17K02E9YF5: 34" %}
{{ string | split(': ')[-1] }}
```