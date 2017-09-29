TERMINAL 1: $ ./CommunicationHandler /...../config_centauro.yaml

TERMINAL 2: $ DummyMain /...../config_centauro.yaml

TERMINAL 3: $ roscore

TERMINAL 4: $ rviz

To turn off the filter:

TERMINAL 5: $ rosservice call /XBotCommunicationPlugin_cmd "cmd: 'filter OFF'"