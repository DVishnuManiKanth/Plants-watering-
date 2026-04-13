# -------------------------------------------------
# SWITCH
# -------------------------------------------------
switch:
  - platform: gpio
    name: "Roof Garden"
    id: relay_output
    pin:
      number: 4
      inverted: true
      mode:
        output: true
        open_drain: true
    restore_mode: ALWAYS_OFF

# -------------------------------------------------
# TIMER SETTING
# -------------------------------------------------
number:
  - platform: template
    name: "Pump Timer Duration"
    id: pump_duration
    min_value: 1
    max_value: 180
    step: 1
    unit_of_measurement: "min"
    optimistic: true
    restore_value: true
    mode: box

# -------------------------------------------------
# GLOBAL VARIABLES
# -------------------------------------------------
globals:
  - id: remaining_time
    type: int
    restore_value: no
    initial_value: '0'

  - id: run_time_global
    type: int
    restore_value: no
    initial_value: '0'

# -------------------------------------------------
# STATUS SENSOR
# -------------------------------------------------
text_sensor:
  - platform: template
    name: "Pump Status"
    id: pump_status
    icon: "mdi:water-pump"

# -------------------------------------------------
# PUMP SCRIPT WITH COOLDOWN
# -------------------------------------------------
script:
  - id: pump_timer
    mode: restart
    then:
      - lambda: |-
          id(remaining_time) = (int) id(pump_duration).state;

      - while:
          condition:
            lambda: 'return id(remaining_time) > 0;'
          then:

            # RUN MODE
            - text_sensor.template.publish:
                id: pump_status
                state: "Running"

            - switch.turn_on: relay_output

            - lambda: |-
                int run_time = id(remaining_time) > 5 ? 5 : id(remaining_time);
                id(remaining_time) -= run_time;
                id(run_time_global) = run_time;

            - delay: !lambda 'return id(run_time_global) * 60000;'

            - switch.turn_off: relay_output

            # COOLDOWN MODE
            - if:
                condition:
                  lambda: 'return id(remaining_time) > 0;'
                then:
                  - text_sensor.template.publish:
                      id: pump_status
                      state: "Cooling Down"

                  - delay: 2min

      - text_sensor.template.publish:
          id: pump_status
          state: "Idle"

# -------------------------------------------------
# BUTTON
# -------------------------------------------------
button:
  - platform: template
    name: "Start Pump Timer"
    on_press:
      - script.execute: pump_timer
