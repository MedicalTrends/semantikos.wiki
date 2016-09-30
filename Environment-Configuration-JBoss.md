`// TODO: Add previous steps`


## JAVA OPTIONS

### Disable COERCE_TO_ZERO option

`sudo gedit $JBOSS_HOME/bin/standalone.conf`

    ...
    #
    # Specify options to pass to the Java VM.
    #
    if [ "x$JAVA_OPTS" = "x" ]; then
       ...
       JAVA_OPTS="$JAVA_OPTS -Dorg.apache.el.parser.COERCE_TO_ZERO=false"
    else
       echo "JAVA_OPTS already set in environment; overriding default settings with values: $JAVA_OPTS"
    fi
    ...
