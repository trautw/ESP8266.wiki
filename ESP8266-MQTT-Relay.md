Work in Progress:

## home-assistant
Home automation user interface: https://home-assistant.io/

config/configuration.yaml

    switch 4:
      platform: mqtt
      name: "Relay1"
      command_topic: "sometopic/relay1/set"
      state_topic:   "sometopic/relay1/state"
      qos: 0
      optimistic: false

## mqttwarn
Swiss knife for MQTT: https://github.com/jpmens/mqttwarn/wiki

mqttwarn.ini

    functions = 'ctfuncs'
    
    [config:mqtt]
    hostname =  'test.mosquitto.org'
    port =  1883
    qos =  0
    retain =  False
    targets = {
      'relay1_set'  : [ 'sometopic/575541/18-FE-34-08-C8-35/run' ],
      'relay1_state' : [ 'sometopic/relay1/state' ],
    }
    
    [somesubject/relay1/set]
    targets = file:mylog, mqtt:relay1_set
    format  =  set_relay1()

    [chtw.de/575541/18-FE-34-08-C8-35/state]
    targets = file:mylog, mqtt:relay1_state

ctfuncs.py:

    def set_relay1(data):
      payload = data.get('payload')
      msg = "{ \"action\": [ \
        \"return nil\" ] }"
      if payload == 'ON':
        msg = "{ \"action\": [ \
          \"local pin = gpioid[5]\", \
          \"gpio.mode(pin,gpio.OUTPUT)\", \
          \"gpio.write(pin, gpio.HIGH)\", \
          \"return 'ON'\" ] }"
      if payload == 'OFF':
        msg = "{ \"action\": [ \
          \"local pin = gpioid[5]\", \
          \"gpio.mode(pin,gpio.OUTPUT)\", \
          \"gpio.write(pin, gpio.LOW)\", \
          \"return 'OFF'\" ] }"
      return msg

## MQTT Command Execution

## ASP8266 Relay

