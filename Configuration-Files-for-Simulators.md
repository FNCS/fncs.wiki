A FNCS simulator must be properly configured in order to connect to the fncs_broker application.  A proper configuration includes, at minimum, a globally unique name for the simulator.  And unless the simulator only publishes data values (e.g., a weather sim), then the simulator must indicate to the fncs_broker the topics it wants to subscribe to.

## ZPL formatted configuration file

Before receiving a published value from another simulator, you must configure your simulator to subscribe to the topics of interest. This is done using a ZPL-formatted file. Details about the ZPL format can be found at the ZeroMQ website (http://rfc.zeromq.org/spec:4).

Each simulator should have a corresponding "fncs.zpl" file. By default, the fncs.zpl is assumed to be in the current working directory where the simulator is launched. Otherwise, you can specify the name and/or location of the file using the environment variable FNCS_CONFIG_FILE.  For example, `export FNCS_CONFIG_FILE="some_other_file.zpl"`.

The following code block is an example of the fncs.zpl file. The inline comments in the code block indicate which fields are required. In short, the only required fields are the name, time_delta, and broker address. The subscriptions are actually optional (think of a weather simulator that only reports the temperature but does not receive data). However, if you specify a subscription, each subscription has some required values and some optional values.

```
name = sim1                 # required; across the co-simulation, all names must be unique
time_delta = 1s             # optional; format is <number><unit>; smallest time step supported by the simulator; defaults to 1s
broker = tcp://localhost:5570   # optional; broker location; defaults to tcp://localhost:5570
values                      # optional; list of exact-string-matching topic subscriptions
    foo                     # required; lookup key, which is what you pass to fncs::get_value() in your code
        topic = some_topic  # required; format is any reasonable string (not a regex)
        default = 10        # optional; default value
        type = int          # optional; currently unused; data type
        list = false        # optional; defaults to "false"; whether incoming values queue up (true) or overwrite the last value (false)
    bar                     # see "foo" above
        topic = other_topic # see "foo" above
        default = 0.1       # see "foo" above; here we used a floating point default
        type = double       # see "foo" above
        list = true         # see "foo" above; this is the only difference between "foo" and "bar" here
```

Given the above configuration file, a C++ simulator would call `fncs::get_value("foo")` in order to access the subscription value for "some_topic".  The "list" attribute indicates whether subscription values queue up instead of the default behavior of the last value received overwriting any previous value.  This could be used to aggregate values to a common subscription topic, for example, to average the values within your simulator.

## Alternative YAML formatted configuration file

The ZPL format can be rather restrictive.  For example, any "key = value" pair in the ZPL file does not allow for spaces in the name but it does allow for spaces in the value.  This means that for any subscription lookup key, spaces are not allowed.  The YAML format does allow for spaces in the lookup key.  Here is a sample YAML configuration file that should be identical to the above ZPL file.

```yaml
name: sim1                 # required; across the co-simulation, all names must be unique
time_delta: 1s             # optional; format is <number><unit>; smallest time step supported by the simulator; defaults to 1s
broker: tcp://localhost:5570   # optional; broker location; defaults to tcp://localhost:5570
values:                    # optional; list of exact-string-matching topic subscriptions
    foo with space:        # required; lookup key, which is what you pass to fncs::get_value() in your code
        topic: some_topic  # required; format is any reasonable string (not a regex)
        default: 10        # optional; default value
        type: int          # optional; currently unused; data type
        list: false        # optional; defaults to "false"; whether incoming values queue up (true) or overwrite the last value (false)
    bar:                   # see "foo" above
        topic: other_topic # see "foo" above
        default: 0.1       # see "foo" above; here we used a floating point default
        type: double       # see "foo" above
        list: true         # see "foo" above; this is the only difference between "foo" and "bar" here
```