The finite state machine for [machine actions](https://docs.chef.io/provisioning.html#id62):


### main steps

```:allocate``` go get a receipt that says someone will give you some ssh

```:ready``` keep showing them the receipt till they let you ssh in

```:setup``` ssh in and install chef-client, copy over chef-related data

```:converge_only``` run chef-client, but only if ```:ready```

### misc

```:converge``` default and alias for doing all of the above in order

```:stop``` power off? How do I get it back on again?

When writing a machine driver, you'll need to implement:

```allocate_machine()```

```ready_machine()```

```connect_to_machine()```

```start_machine()```

```stop_machine()```

```destroy_machine()```

```transport_for()```

These functions coordinate using the following parameters:

```action_handler```

```machine_spec```

```machine_options```